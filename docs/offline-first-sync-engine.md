# Offline-First Sync Engine Playbook

A production guide for building reliable offline-first mobile applications using the Outbox Pattern.

---

## Architecture Overview

The sync engine consists of four layers working in sequence:

```
Local DB (Room/SQLite)
        │
        ▼
  Outbox Queue (pending operations table)
        │
        ▼
Background Sync Worker (WorkManager)
        │
        ▼
  Remote API (REST / GraphQL)
```

**Write path:** Every user action writes atomically to both the domain table and the outbox table inside a single Room transaction. The UI reflects the local write immediately.

**Sync path:** A background WorkManager task reads unprocessed outbox entries, sends them to the server with idempotency keys, and marks them complete on success or increments their retry count on failure.

**Read path:** The UI always reads from the local database. Remote data is synced down separately (pull sync) and merged into local tables.

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Android App
    participant DB as Room DB
    participant Outbox as Outbox Table
    participant Worker as SyncWorker
    participant API as Remote API

    App->>DB: beginTransaction()
    App->>DB: INSERT INTO domain_table (data)
    App->>Outbox: INSERT INTO outbox (operation, payload, idempotency_key, status=PENDING)
    App->>DB: commit()
    App-->>App: Update UI from local DB

    loop Background sync (WorkManager)
        Worker->>Outbox: SELECT * WHERE status = PENDING ORDER BY created_at
        Outbox-->>Worker: List<OutboxEntity>

        Worker->>API: POST /sync {payload, idempotency_key}
        alt Success (2xx)
            API-->>Worker: 200 OK
            Worker->>Outbox: UPDATE status = COMPLETED
        else Retriable failure (5xx / timeout)
            API-->>Worker: 500 / timeout
            Worker->>Outbox: UPDATE retry_count++, next_retry_at = exponentialBackoff()
            Note over Worker: Retry later with exponential backoff
        else Non-retriable failure (4xx except 409)
            API-->>Worker: 400 Bad Request
            Worker->>Outbox: UPDATE status = FAILED, error_message
            Note over Worker: Dead-letter — alert or discard
        else Conflict (409)
            API-->>Worker: 409 Conflict
            Worker->>Worker: Apply conflict resolution strategy
            Worker->>Outbox: UPDATE status = COMPLETED or CONFLICT_RESOLVED
        end
    end
```

---

## Idempotency

Every outbox entry carries an idempotency key generated at write time. The server uses this key to deduplicate retries.

### Key Generation

```kotlin
fun generateIdempotencyKey(userId: String, entityId: String, operationType: String): String {
    // Deterministic key: same operation from the same user on the same entity always produces the same key
    val raw = "$userId:$entityId:$operationType"
    return UUID.nameUUIDFromBytes(raw.toByteArray()).toString()
}
```

For non-idempotent operations where the same entity can be mutated multiple times (e.g., multiple "add comment" on the same post), include a client-generated sequence number:

```kotlin
fun generateIdempotencyKey(userId: String, entityId: String, operationType: String, sequence: Long): String {
    val raw = "$userId:$entityId:$operationType:$sequence"
    return UUID.nameUUIDFromBytes(raw.toByteArray()).toString()
}
```

### Server Contract

- The server must store idempotency keys with a TTL (e.g., 24 hours).
- If a request arrives with a key already processed, return the original response (200/201) without re-executing the operation.
- Return `409 Conflict` only for genuine data conflicts, not for duplicate requests.

### Client Handling of 409

On receiving a `409`, the client does not retry with the same payload. Instead it fetches the latest server state for the affected entity and resolves the conflict before creating a new outbox entry with a new idempotency key.

---

## Conflict Resolution Strategies

### 1. Last-Write-Wins (LWW)

The write with the latest `updated_at` timestamp wins. Simple to implement but can silently discard user edits.

**When to use:** Non-critical fields like display preferences, notification settings, UI state.

```kotlin
fun resolveLastWriteWins(local: Entity, remote: Entity): Entity {
    return if (local.updatedAt >= remote.updatedAt) local else remote
}
```

**Risk:** Clock skew across devices can produce incorrect outcomes. Mitigate by using server-assigned logical timestamps (Lamport clocks or vector clocks) rather than wall-clock time.

### 2. Server-Wins

The remote copy always takes precedence. Local changes are discarded on conflict.

**When to use:** Financial records, inventory counts, any domain where consistency matters more than local edits.

```kotlin
fun resolveServerWins(local: Entity, remote: Entity): Entity {
    return remote
}
```

After applying server-wins, delete or tombstone the conflicting outbox entry and notify the user that their change was overridden.

### 3. Three-Way Merge

Compare the local edit, the remote edit, and the common ancestor. Merge non-overlapping field changes; flag overlapping changes for user resolution.

**When to use:** Collaborative documents, shared notes, any object where both sides may have changed different fields.

```kotlin
data class MergeResult<T>(
    val merged: T,
    val hasConflicts: Boolean,
    val conflictingFields: List<String>
)

fun resolveThreeWayMerge(ancestor: NoteEntity, local: NoteEntity, remote: NoteEntity): MergeResult<NoteEntity> {
    val conflictingFields = mutableListOf<String>()

    // Title: both sides changed from ancestor — conflict
    val mergedTitle = when {
        local.title == ancestor.title -> remote.title          // only remote changed
        remote.title == ancestor.title -> local.title          // only local changed
        local.title == remote.title -> local.title             // both changed to same value
        else -> {
            conflictingFields.add("title")
            local.title  // keep local for now; surface to user
        }
    }

    // Body: same logic
    val mergedBody = when {
        local.body == ancestor.body -> remote.body
        remote.body == ancestor.body -> local.body
        local.body == remote.body -> local.body
        else -> {
            conflictingFields.add("body")
            local.body
        }
    }

    return MergeResult(
        merged = local.copy(title = mergedTitle, body = mergedBody, updatedAt = System.currentTimeMillis()),
        hasConflicts = conflictingFields.isNotEmpty(),
        conflictingFields = conflictingFields
    )
}
```

---

## Failure Scenarios

### Network Timeout

- WorkManager retries the job automatically via `BackoffCriteria.EXPONENTIAL`.
- The outbox entry stays `PENDING`; `next_retry_at` is set using exponential backoff with jitter to avoid thundering-herd retries from many devices simultaneously.
- Cap maximum backoff (e.g., 1 hour) so entries don't stall indefinitely.

### 500 / Server Errors

- Treat as retriable. Increment `retry_count`.
- After `MAX_RETRIES` (e.g., 10), move entry to `DEAD_LETTER` status and log to your crash/analytics platform.
- Expose a user-facing "Sync failed" indicator so the user knows their data has not reached the server.

### Partial Sync

- Use a transaction when marking a batch of outbox entries complete. If the transaction fails mid-batch, entries remain `PENDING` and will be retried.
- Never delete an outbox entry before the server confirms success.
- Implement a `last_synced_at` cursor for pull-sync so interrupted downloads resume from where they left off rather than re-downloading the full dataset.

### Outbox Table Growth

- Prune `COMPLETED` entries older than 7 days via a periodic cleanup worker.
- Alert if `PENDING` count exceeds a threshold — it indicates a persistent sync problem.

---

## Code Snippets (Kotlin / Room / WorkManager)

### OutboxEntity (Room)

```kotlin
import androidx.room.Entity
import androidx.room.PrimaryKey

enum class OutboxStatus { PENDING, COMPLETED, FAILED, DEAD_LETTER }

@Entity(tableName = "outbox")
data class OutboxEntity(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,

    /** Logical operation type, e.g. "CREATE_NOTE", "UPDATE_PROFILE" */
    val operationType: String,

    /** JSON-serialized payload */
    val payload: String,

    /** Deterministic idempotency key — see generation logic above */
    val idempotencyKey: String,

    val status: OutboxStatus = OutboxStatus.PENDING,

    /** Wall-clock millis when this entry was created */
    val createdAt: Long = System.currentTimeMillis(),

    /** Epoch millis before which this entry must not be retried */
    val nextRetryAt: Long = 0L,

    val retryCount: Int = 0,

    /** Max retries before moving to DEAD_LETTER */
    val maxRetries: Int = 10,

    /** Last error message for observability */
    val errorMessage: String? = null
)
```

### OutboxDao (Room)

```kotlin
import androidx.room.Dao
import androidx.room.Insert
import androidx.room.Query
import androidx.room.Update

@Dao
interface OutboxDao {

    @Insert
    suspend fun insert(entry: OutboxEntity): Long

    @Query("SELECT * FROM outbox WHERE status = 'PENDING' AND next_retry_at <= :now ORDER BY created_at ASC LIMIT :batchSize")
    suspend fun getPendingEntries(now: Long = System.currentTimeMillis(), batchSize: Int = 50): List<OutboxEntity>

    @Update
    suspend fun update(entry: OutboxEntity)

    @Query("DELETE FROM outbox WHERE status = 'COMPLETED' AND created_at < :cutoff")
    suspend fun pruneCompleted(cutoff: Long)

    @Query("SELECT COUNT(*) FROM outbox WHERE status = 'PENDING'")
    suspend fun pendingCount(): Int
}
```

### SyncWorker with Exponential Backoff

```kotlin
import android.content.Context
import androidx.hilt.work.HiltWorker
import androidx.work.BackoffPolicy
import androidx.work.CoroutineWorker
import androidx.work.ExistingWorkPolicy
import androidx.work.OneTimeWorkRequestBuilder
import androidx.work.WorkManager
import androidx.work.WorkerParameters
import dagger.assisted.Assisted
import dagger.assisted.AssistedInject
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.util.concurrent.TimeUnit
import kotlin.math.min
import kotlin.math.pow
import kotlin.random.Random

@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val outboxDao: OutboxDao,
    private val syncApi: SyncApi
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        val pending = outboxDao.getPendingEntries(now = System.currentTimeMillis())

        if (pending.isEmpty()) return@withContext Result.success()

        var allSucceeded = true

        for (entry in pending) {
            val outcome = syncEntry(entry)
            if (!outcome) allSucceeded = false
        }

        // Signal WorkManager to retry the job if any entries remain pending
        if (!allSucceeded) Result.retry() else Result.success()
    }

    private suspend fun syncEntry(entry: OutboxEntity): Boolean {
        return try {
            val response = syncApi.sync(
                idempotencyKey = entry.idempotencyKey,
                operationType = entry.operationType,
                payload = entry.payload
            )

            when {
                response.isSuccessful -> {
                    outboxDao.update(entry.copy(status = OutboxStatus.COMPLETED))
                    true
                }
                response.code() == 409 -> {
                    // Conflict — apply resolution strategy externally, mark as handled
                    outboxDao.update(entry.copy(status = OutboxStatus.FAILED, errorMessage = "Conflict: ${response.code()}"))
                    false
                }
                response.code() in 400..499 -> {
                    // Non-retriable client error
                    outboxDao.update(entry.copy(
                        status = OutboxStatus.DEAD_LETTER,
                        errorMessage = "Non-retriable: ${response.code()}"
                    ))
                    false
                }
                else -> {
                    // 5xx or unexpected: schedule retry
                    scheduleRetry(entry, "Server error: ${response.code()}")
                    false
                }
            }
        } catch (e: Exception) {
            // Network timeout, DNS failure, etc.
            scheduleRetry(entry, e.message ?: "Unknown network error")
            false
        }
    }

    private suspend fun scheduleRetry(entry: OutboxEntity, errorMessage: String) {
        val newRetryCount = entry.retryCount + 1

        if (newRetryCount >= entry.maxRetries) {
            outboxDao.update(entry.copy(
                status = OutboxStatus.DEAD_LETTER,
                retryCount = newRetryCount,
                errorMessage = "Max retries exceeded. Last error: $errorMessage"
            ))
            return
        }

        // Exponential backoff with jitter: base * 2^attempt + random(0..base)
        val baseDelayMs = 5_000L
        val maxDelayMs = 3_600_000L // 1 hour cap
        val exponential = baseDelayMs * 2.0.pow(newRetryCount.toDouble()).toLong()
        val jitter = Random.nextLong(0, baseDelayMs)
        val delay = min(exponential + jitter, maxDelayMs)

        outboxDao.update(entry.copy(
            retryCount = newRetryCount,
            nextRetryAt = System.currentTimeMillis() + delay,
            errorMessage = errorMessage
        ))
    }

    companion object {
        private const val WORK_NAME = "offline_sync_worker"

        fun enqueue(workManager: WorkManager) {
            val request = OneTimeWorkRequestBuilder<SyncWorker>()
                .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
                .build()

            workManager.enqueueUniqueWork(
                WORK_NAME,
                ExistingWorkPolicy.KEEP, // Don't start a second run if one is already running
                request
            )
        }
    }
}
```

### RepositoryImpl with Atomic Outbox Write

```kotlin
import androidx.room.withTransaction
import kotlinx.serialization.encodeToString
import kotlinx.serialization.json.Json
import javax.inject.Inject

class NoteRepositoryImpl @Inject constructor(
    private val db: AppDatabase,
    private val noteDao: NoteDao,
    private val outboxDao: OutboxDao,
    private val workManager: WorkManager
) : NoteRepository {

    override suspend fun createNote(note: NoteEntity) {
        db.withTransaction {
            // 1. Write to domain table
            noteDao.insert(note)

            // 2. Write to outbox atomically in the same transaction
            val payload = Json.encodeToString(note)
            val idempotencyKey = generateIdempotencyKey(
                userId = note.authorId,
                entityId = note.id,
                operationType = "CREATE_NOTE"
            )
            outboxDao.insert(
                OutboxEntity(
                    operationType = "CREATE_NOTE",
                    payload = payload,
                    idempotencyKey = idempotencyKey
                )
            )
        }

        // 3. Trigger sync — WorkManager will coalesce duplicate requests via KEEP policy
        SyncWorker.enqueue(workManager)
    }

    override suspend fun updateNote(note: NoteEntity) {
        db.withTransaction {
            noteDao.update(note)

            val payload = Json.encodeToString(note)
            val idempotencyKey = generateIdempotencyKey(
                userId = note.authorId,
                entityId = note.id,
                operationType = "UPDATE_NOTE",
                sequence = note.localVersion
            )
            outboxDao.insert(
                OutboxEntity(
                    operationType = "UPDATE_NOTE",
                    payload = payload,
                    idempotencyKey = idempotencyKey
                )
            )
        }

        SyncWorker.enqueue(workManager)
    }

    override suspend fun deleteNote(noteId: String, authorId: String) {
        db.withTransaction {
            noteDao.deleteById(noteId)

            val payload = Json.encodeToString(mapOf("noteId" to noteId))
            val idempotencyKey = generateIdempotencyKey(
                userId = authorId,
                entityId = noteId,
                operationType = "DELETE_NOTE"
            )
            outboxDao.insert(
                OutboxEntity(
                    operationType = "DELETE_NOTE",
                    payload = payload,
                    idempotencyKey = idempotencyKey
                )
            )
        }

        SyncWorker.enqueue(workManager)
    }
}
```

---

## Trade-Offs

| Dimension | Online-First | Offline-First | Hybrid |
|---|---|---|---|
| **Data freshness** | Always fresh | Stale until synced | Fresh when online, stale when offline |
| **UX when offline** | Broken / blocked | Fully functional | Degraded but functional |
| **Implementation complexity** | Low | High (outbox, conflict resolution) | Medium |
| **Conflict risk** | None (single source of truth) | High if users edit same data on multiple devices | Medium |
| **Server load** | Every interaction hits server | Batched sync reduces peak load | Mixed |
| **Storage requirement** | Minimal local storage | Full local copy of relevant data | Partial local cache |
| **Suitable for** | Real-time tools (chat, trading) | Field apps, note-taking, low-connectivity environments | Most consumer apps |
| **Consistency guarantee** | Strong consistency | Eventual consistency | Eventual consistency |
| **Battery / network cost** | Per-operation network calls | Batched — lower radio wake frequency | Medium |

### Recommendation

Use **offline-first** for apps where users work in low-connectivity environments (field service, travel, rural areas) or where perceived performance matters more than strict consistency. Use **online-first** for domains that require real-time accuracy (payments, inventory, collaborative live editing). Use **hybrid** for most consumer apps: cache reads locally, write to server immediately when online, queue writes in the outbox when offline.
