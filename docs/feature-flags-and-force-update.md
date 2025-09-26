# Feature Flags, Kill Switch, and Force Update Playbook

A production guide for controlling feature rollout, emergency disabling broken features, and enforcing minimum app versions on Android.

---

## Architecture Overview

```
Remote Config (Firebase / LaunchDarkly / self-hosted)
        │
        ▼
Local Cache (SharedPreferences / Room)
        │
        ▼
Flag Evaluator
  ┌─────┴──────────────────────────────────┐
  │  - Is flag enabled?                    │
  │  - Is user in rollout bucket?          │
  │  - Is kill switch active?              │
  │  - Is user on a minimum app version?   │
  └─────┬──────────────────────────────────┘
        │
        ▼
Feature Code / UI / Force Update Dialog
```

**Write-once, read-many:** Flags are fetched from the remote config service on app start (and periodically). The local cache is the source of truth during the session. If the remote fetch fails, the cache serves stale values; if the cache is also empty, safe hardcoded defaults apply.

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant Cache as Local Cache
    participant Remote as Remote Config
    participant Eval as Flag Evaluator
    participant UI as Feature / UI

    App->>Remote: Fetch flags on app start (async, non-blocking)
    Remote-->>App: Flag values {feature_x: true, kill_chat: false, min_version: "5.0"}

    App->>Cache: Store flag values + timestamp

    Note over App,UI: App renders immediately using cached/default values

    App->>Cache: Read cached flags
    Cache-->>App: Cached flag values (or defaults if cache empty)

    App->>Eval: evaluate("feature_x", userId)
    Eval->>Eval: Check kill switch → Check rollout bucket → Check version
    Eval-->>App: true / false

    alt Flag enabled for this user
        App->>UI: Show new feature
    else Flag disabled or kill switch active
        App->>UI: Show old behavior / hide feature
    end

    App->>Eval: evaluate("min_version", installedVersion)
    alt Installed version below min_version
        Eval-->>App: FORCE_UPDATE required
        App->>UI: Show blocking force-update dialog
    else Version is acceptable
        Eval-->>App: OK
    end
```

---

## Kill Switch Pattern

A kill switch is a feature flag with the specific purpose of instantly disabling a broken feature without shipping a hotfix. It differs from a regular feature flag in that:

1. Its **default value is `true`** (feature enabled). An empty cache still enables the feature.
2. Setting it to `false` on the server disables the feature for all users within the next fetch cycle.
3. It is checked before any feature-specific flag evaluation.

```kotlin
// Flag names as constants — prevents typos and enables refactoring.
object FlagKeys {
    const val KILL_CHAT_FEATURE = "kill_switch_chat"
    const val KILL_PAYMENTS_FEATURE = "kill_switch_payments"
    const val ENABLE_NEW_CHECKOUT = "enable_new_checkout"
    const val CHECKOUT_ROLLOUT_PERCENT = "checkout_rollout_percent"
    const val MIN_APP_VERSION = "min_app_version"
    const val SOFT_UPDATE_VERSION = "soft_update_version"
}
```

Usage at a feature entry point:

```kotlin
class ChatViewModel @Inject constructor(
    private val flags: FeatureFlagManager
) : ViewModel() {

    val isChatAvailable: Boolean
        get() = !flags.getBoolean(FlagKeys.KILL_CHAT_FEATURE, defaultValue = false)
        // Kill switch default is false (not killed). If the remote value is true, the feature is killed.
        // Convention: kill switch flag value = true means "kill this feature".
}
```

---

## Phased Rollout with Deterministic User Bucketing

A phased rollout gradually exposes a feature to an increasing percentage of users. Deterministic bucketing ensures:
- A user always lands in the same bucket across sessions and devices.
- Raising the rollout percentage from 10% to 20% adds new users but does not remove the original 10%.

### Bucketing Algorithm

```kotlin
import java.nio.charset.StandardCharsets
import java.security.MessageDigest

object RolloutBucketer {

    /**
     * Assigns a user to a bucket in [0, 100).
     *
     * Uses SHA-256 of "${flagName}:${userId}" so that:
     * - Different flags produce independent buckets for the same user.
     * - The same user always lands in the same bucket for the same flag.
     */
    fun getBucket(flagName: String, userId: String): Int {
        val input = "$flagName:$userId"
        val digest = MessageDigest.getInstance("SHA-256")
        val hash = digest.digest(input.toByteArray(StandardCharsets.UTF_8))

        // Take the first 4 bytes of the hash and interpret as an unsigned integer.
        val value = ((hash[0].toLong() and 0xFF) shl 24) or
                    ((hash[1].toLong() and 0xFF) shl 16) or
                    ((hash[2].toLong() and 0xFF) shl 8) or
                     (hash[3].toLong() and 0xFF)

        return (value % 100).toInt()
    }

    /**
     * Returns true if the user is in the rollout for the given flag.
     *
     * @param rolloutPercent  Value in [0, 100]. 0 = nobody, 100 = everybody.
     */
    fun isInRollout(flagName: String, userId: String, rolloutPercent: Int): Boolean {
        if (rolloutPercent <= 0) return false
        if (rolloutPercent >= 100) return true
        return getBucket(flagName, userId) < rolloutPercent
    }
}
```

---

## Force Update: Minimum Version Check

### Flow

1. On app start, the `ForceUpdateChecker` reads `min_app_version` and `soft_update_version` from the local flag cache.
2. If the installed version is below `min_app_version`, show a **blocking dialog** that cannot be dismissed. Clicking the button opens the Play Store. The app does not proceed.
3. If the installed version is below `soft_update_version` but at or above `min_app_version`, show a **dismissible banner** recommending the update.

```kotlin
import android.content.pm.PackageManager
import javax.inject.Inject

data class UpdateStatus(
    val isForceUpdateRequired: Boolean,
    val isSoftUpdateAvailable: Boolean,
    val minVersion: String,
    val currentVersion: String
)

class ForceUpdateChecker @Inject constructor(
    private val flags: FeatureFlagManager,
    private val packageManager: PackageManager,
    private val packageName: String
) {
    fun check(): UpdateStatus {
        val currentVersion = try {
            packageManager.getPackageInfo(packageName, 0).versionName ?: "0.0.0"
        } catch (e: PackageManager.NameNotFoundException) {
            "0.0.0"
        }

        val minVersion = flags.getString(FlagKeys.MIN_APP_VERSION, defaultValue = "0.0.0")
        val softVersion = flags.getString(FlagKeys.SOFT_UPDATE_VERSION, defaultValue = "0.0.0")

        return UpdateStatus(
            isForceUpdateRequired = SemanticVersion.parse(currentVersion) < SemanticVersion.parse(minVersion),
            isSoftUpdateAvailable = SemanticVersion.parse(currentVersion) < SemanticVersion.parse(softVersion),
            minVersion = minVersion,
            currentVersion = currentVersion
        )
    }
}

/** Minimal semantic version comparison (major.minor.patch). */
data class SemanticVersion(val major: Int, val minor: Int, val patch: Int) : Comparable<SemanticVersion> {
    override fun compareTo(other: SemanticVersion): Int {
        if (major != other.major) return major.compareTo(other.major)
        if (minor != other.minor) return minor.compareTo(other.minor)
        return patch.compareTo(other.patch)
    }

    companion object {
        fun parse(version: String): SemanticVersion {
            val parts = version.trim().split(".").map { it.toIntOrNull() ?: 0 }
            return SemanticVersion(
                major = parts.getOrElse(0) { 0 },
                minor = parts.getOrElse(1) { 0 },
                patch = parts.getOrElse(2) { 0 }
            )
        }
    }
}
```

---

## Kotlin Code: FeatureFlagManager with Firebase Remote Config

```kotlin
import com.google.firebase.ktx.Firebase
import com.google.firebase.remoteconfig.FirebaseRemoteConfig
import com.google.firebase.remoteconfig.ktx.remoteConfig
import com.google.firebase.remoteconfig.ktx.remoteConfigSettings
import kotlinx.coroutines.tasks.await
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class FeatureFlagManager @Inject constructor(
    private val userId: String,          // Injected from the auth session
    private val appVersionName: String   // Injected from BuildConfig.VERSION_NAME
) {
    private val remoteConfig: FirebaseRemoteConfig = Firebase.remoteConfig

    init {
        // Define safe defaults — these are used before the first successful fetch
        // and when the remote fetch fails.
        val defaults = mapOf(
            FlagKeys.KILL_CHAT_FEATURE to false,
            FlagKeys.KILL_PAYMENTS_FEATURE to false,
            FlagKeys.ENABLE_NEW_CHECKOUT to false,
            FlagKeys.CHECKOUT_ROLLOUT_PERCENT to 0L,
            FlagKeys.MIN_APP_VERSION to "0.0.0",
            FlagKeys.SOFT_UPDATE_VERSION to "0.0.0"
        )
        remoteConfig.setDefaultsAsync(defaults)

        val settings = remoteConfigSettings {
            // 1 hour fetch interval in production; 0 during development for fast iteration.
            minimumFetchIntervalInSeconds = 3600
        }
        remoteConfig.setConfigSettingsAsync(settings)
    }

    /**
     * Fetches and activates the latest remote config values.
     * Call this once on app start, in the background.
     * Does not block the UI — the app uses cached/default values immediately.
     */
    suspend fun fetchAndActivate() {
        try {
            remoteConfig.fetchAndActivate().await()
        } catch (e: Exception) {
            // Fetch failed — remote config continues using the last cached values or defaults.
            // Log but do not crash.
            AppLogger.w("FeatureFlagManager", "Remote config fetch failed: ${e.message}")
        }
    }

    /**
     * Returns true if a boolean flag is enabled for the current user.
     * Kill switch flags: a flag value of `true` means "kill the feature" (disabled for user).
     * Feature flags: a flag value of `true` means "feature is enabled".
     */
    fun getBoolean(key: String, defaultValue: Boolean = false): Boolean {
        return remoteConfig.getBoolean(key)
    }

    fun getString(key: String, defaultValue: String = ""): String {
        return remoteConfig.getString(key).ifEmpty { defaultValue }
    }

    fun getLong(key: String, defaultValue: Long = 0L): Long {
        return remoteConfig.getLong(key)
    }

    /**
     * Evaluates whether a feature is enabled for the current user,
     * considering the kill switch and percentage-based rollout.
     */
    fun isFeatureEnabled(featureFlagKey: String, rolloutPercentKey: String, killSwitchKey: String? = null): Boolean {
        // 1. Check kill switch first — highest priority.
        if (killSwitchKey != null && getBoolean(killSwitchKey, defaultValue = false)) {
            return false
        }

        // 2. Check if the feature flag itself is enabled at all.
        if (!getBoolean(featureFlagKey, defaultValue = false)) {
            return false
        }

        // 3. Check rollout percentage — is this user in the rollout bucket?
        val rolloutPercent = getLong(rolloutPercentKey, defaultValue = 0L).toInt()
        return RolloutBucketer.isInRollout(featureFlagKey, userId, rolloutPercent)
    }
}
```

### Usage in a ViewModel

```kotlin
class CheckoutViewModel @Inject constructor(
    private val flags: FeatureFlagManager,
    private val forceUpdateChecker: ForceUpdateChecker
) : ViewModel() {

    private val _uiState = MutableStateFlow<CheckoutUiState>(CheckoutUiState.Loading)
    val uiState = _uiState.asStateFlow()

    init {
        viewModelScope.launch {
            // Run flag fetch and force update check in parallel.
            val fetchJob = async { flags.fetchAndActivate() }
            val updateStatus = forceUpdateChecker.check()

            if (updateStatus.isForceUpdateRequired) {
                _uiState.value = CheckoutUiState.ForceUpdateRequired(updateStatus.minVersion)
                return@launch
            }

            fetchJob.await()

            val useNewCheckout = flags.isFeatureEnabled(
                featureFlagKey = FlagKeys.ENABLE_NEW_CHECKOUT,
                rolloutPercentKey = FlagKeys.CHECKOUT_ROLLOUT_PERCENT,
                killSwitchKey = FlagKeys.KILL_PAYMENTS_FEATURE
            )

            _uiState.value = if (useNewCheckout) {
                CheckoutUiState.NewCheckout
            } else {
                CheckoutUiState.LegacyCheckout
            }
        }
    }
}

sealed class CheckoutUiState {
    object Loading : CheckoutUiState()
    object NewCheckout : CheckoutUiState()
    object LegacyCheckout : CheckoutUiState()
    data class ForceUpdateRequired(val minVersion: String) : CheckoutUiState()
}
```

### Force Update Dialog (Compose)

```kotlin
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.platform.LocalContext
import android.content.Intent
import android.net.Uri

@Composable
fun ForceUpdateDialog(minVersion: String, packageName: String) {
    val context = LocalContext.current

    AlertDialog(
        onDismissRequest = { /* Not dismissible — user must update */ },
        title = { Text("Update Required") },
        text = {
            Text(
                "This version of the app is no longer supported. " +
                "Please update to version $minVersion or later to continue."
            )
        },
        confirmButton = {
            Button(onClick = {
                val intent = Intent(
                    Intent.ACTION_VIEW,
                    Uri.parse("https://play.google.com/store/apps/details?id=$packageName")
                )
                context.startActivity(intent)
            }) {
                Text("Update Now")
            }
        }
        // No dismissButton — this dialog cannot be closed without updating.
    )
}
```

---

## Failure Scenarios

### Remote Config Fetch Failure → Safe Defaults

Firebase Remote Config (and all remote config services) can fail: network errors, quota exhaustion, server outages.

**Handling:**
1. `fetchAndActivate()` throws or returns a failure result. The SDK automatically falls back to the last successfully fetched values cached on disk.
2. If no disk cache exists (first launch, cleared app data), the in-memory defaults registered via `setDefaultsAsync()` apply.
3. Safe defaults must keep the app functional: all kill switches default to `false` (feature enabled), all rollout percentages default to `0` (no one gets the unproven feature), `min_app_version` defaults to `"0.0.0"` (no forced update).

### Stale Cache

After an extended offline period, the cached flag values may be hours or days old.

**Handling:**
1. On next foreground transition (`onResume`), trigger a background `fetchAndActivate()`.
2. Apply a maximum cache age policy (e.g., 24 hours). If the cache is older than 24 hours, treat all flags as defaulted until a fresh fetch succeeds.
3. Never block the UI waiting for the fetch. The session starts with stale values; the next session starts fresh.

### Kill Switch Activation Latency

After setting a kill switch to `true` on the server, affected users are protected only after their next fetch cycle (up to `minimumFetchIntervalInSeconds` = 3600s = 1 hour in production).

**Mitigation:**
- For true emergencies, use Firebase Remote Config's **real-time config** (available on the Blaze plan), which pushes updates to open app sessions within 1 minute via a persistent connection.
- Alternatively, trigger a forced fetch on `app.onResume()` with a reduced interval during an active incident.

---

## Trade-Offs

### Remote Config Provider Comparison

| Dimension | Firebase Remote Config | LaunchDarkly | Self-Hosted (Unleash / Flagsmith) |
|---|---|---|---|
| **Cost** | Free up to 1M fetches/day; Blaze for real-time | Expensive at scale ($) | Infrastructure cost only |
| **Real-time push** | Blaze plan only (via FCM) | Yes — SSE-based, < 200ms latency | Depends on implementation |
| **User targeting** | Basic: user properties, audiences | Advanced: rules, segments, % rollout, A/B | Varies by tool |
| **A/B testing** | Basic (Google Optimize, deprecated) | Built-in with metrics | Varies; often manual |
| **Offline support** | Disk cache + in-memory defaults | Local daemon caches flags | Local cache |
| **SDK support** | Android, iOS, Web, Flutter | Android, iOS, Web, Flutter + 20+ more | Android, iOS, Web |
| **Privacy / data residency** | Google infrastructure | US-hosted by default | Full control |
| **Operational overhead** | None (fully managed) | None (fully managed) | High — you operate the flag server |
| **Best suited for** | Small to mid-size apps already on Firebase | Enterprise, complex targeting, compliance | Teams with data residency requirements |

### Flag Evaluation Location

| Strategy | Description | Pros | Cons |
|---|---|---|---|
| **Client-side evaluation** | App downloads all flag values, evaluates locally | No latency, works offline | App receives all flag values (some may be sensitive) |
| **Server-side evaluation** | App sends user context to server, receives evaluated result | Hides flag logic and values | Requires network; adds latency to every flag read |
| **Hybrid** | Bulk-download flags for non-sensitive features; server-evaluate for sensitive ones | Balances performance and privacy | More complexity |

For most mobile apps, **client-side evaluation** is the right default: it works offline, adds no per-request latency, and the flag values themselves are rarely sensitive enough to warrant server-side evaluation.
