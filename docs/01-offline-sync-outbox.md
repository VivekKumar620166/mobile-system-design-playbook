# 01. Offline-First Outbox Sync Engine

## Problem
Mobile clients on flaky 2G/3G networks drop POST mutations if fire-and-forget network calls are used.

## Architecture
- **Write Path (Local SSOT):** Persist mutation locally in SQLite/Room (`visit_outbox` table) with client UUID idempotency key and SHA-256 payload digest before returning control to UI.
- **Sync Path (`WorkManager` / Background Isolate):** Query `PENDING` / `FAILED` rows ordered by `createdAtMs ASC`. Transition row to `SYNCING` -> POST with `Idempotency-Key` header -> mark `SYNCED` on `2xx` or increment `retryCount` and return `Result.retry()` with exponential backoff on `5xx` / timeout.
- **Conflict Resolution:** Last-Write-Wins via server monotonic revision or explicit field-level merge for collaborative edits.
