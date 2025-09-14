# Auth Token Refresh and Security Hardening Playbook

A production guide for handling JWT/OAuth token refresh safely on Android, with SSL pinning and encrypted storage.

---

## The Concurrent 401 Problem

When an access token expires, multiple in-flight requests can all receive a `401 Unauthorized` response simultaneously. A naive implementation launches a separate refresh request for each `401`, which causes:

1. **Thundering herd:** N concurrent token refresh calls to the auth server.
2. **Race condition:** Each refresh call receives a new token and invalidates the previous one. Some requests retry with a token that was already superseded.
3. **Infinite retry loops:** If the refresh call itself triggers further `401` handling, the app deadlocks or loops.

### Solution: Mutex-Serialized Refresh

Serialize the refresh using a coroutine `Mutex`. The first coroutine to acquire the lock performs the refresh. All others suspend on `lock()`. Once the lock is released with the new token, all waiting coroutines retry their original requests with the refreshed token — without issuing any additional refresh calls.

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant R2 as Request 2
    participant R3 as Request 3
    participant Auth as OkHttp Authenticator
    participant Lock as Mutex
    participant Server as Auth Server
    participant API as API Server

    R1->>API: GET /data (access_token_A)
    R2->>API: GET /profile (access_token_A)
    R3->>API: POST /action (access_token_A)

    API-->>R1: 401 Unauthorized
    API-->>R2: 401 Unauthorized
    API-->>R3: 401 Unauthorized

    R1->>Auth: authenticate() called
    R2->>Auth: authenticate() called
    R3->>Auth: authenticate() called

    Auth->>Lock: mutex.tryLock() [R1 acquires]
    Auth->>Lock: mutex.lock() [R2 suspends — waiting]
    Auth->>Lock: mutex.lock() [R3 suspends — waiting]

    Auth->>Server: POST /token/refresh {refresh_token}
    Server-->>Auth: {access_token_B, refresh_token_B}
    Auth->>Auth: Store access_token_B, refresh_token_B
    Auth->>Lock: mutex.unlock()

    Lock-->>R2: Lock acquired — token already refreshed
    Lock-->>R3: Lock acquired — token already refreshed

    Note over R2,R3: Token already refreshed by R1,<br/>skip refresh, retry with token_B

    R1->>API: Retry GET /data (access_token_B)
    R2->>API: Retry GET /profile (access_token_B)
    R3->>API: Retry POST /action (access_token_B)

    API-->>R1: 200 OK
    API-->>R2: 200 OK
    API-->>R3: 200 OK
```

---

## Kotlin OkHttp Authenticator with Mutex

```kotlin
import kotlinx.coroutines.runBlocking
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import okhttp3.Authenticator
import okhttp3.Request
import okhttp3.Response
import okhttp3.Route
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class TokenAuthenticator @Inject constructor(
    private val tokenStorage: TokenStorage,
    private val authApi: AuthApi
) : Authenticator {

    /**
     * Shared mutex — only one refresh attempt runs at a time across all concurrent requests.
     * Uses @Singleton scope so the same instance is shared across all OkHttp calls.
     */
    private val refreshMutex = Mutex()

    override fun authenticate(route: Route?, response: Response): Request? {
        // Avoid infinite loops: if this request itself is a refresh call, bail out.
        if (response.request.url.encodedPath.contains("/token/refresh")) {
            return null
        }

        // Count consecutive 401s. If > 1, the token refresh itself returned 401 — stop retrying.
        if (responseCount(response) >= 2) {
            return null
        }

        return runBlocking {
            refreshMutex.withLock {
                // Check if another coroutine already refreshed while we were waiting for the lock.
                // If the stored token differs from the token that received the 401, it was already refreshed.
                val storedToken = tokenStorage.getAccessToken()
                val requestToken = response.request.header("Authorization")?.removePrefix("Bearer ")

                if (storedToken != null && storedToken != requestToken) {
                    // Token was refreshed by another request while we waited — just retry with new token.
                    response.request.newBuilder()
                        .header("Authorization", "Bearer $storedToken")
                        .build()
                } else {
                    // We are the first to try — perform the actual refresh.
                    performRefresh(response)
                }
            }
        }
    }

    private suspend fun performRefresh(originalResponse: Response): Request? {
        val refreshToken = tokenStorage.getRefreshToken() ?: run {
            // No refresh token stored — user must re-authenticate.
            triggerLogout()
            return null
        }

        return try {
            val refreshResponse = authApi.refreshToken(refreshToken)

            if (refreshResponse.isSuccessful) {
                val body = refreshResponse.body() ?: run {
                    triggerLogout()
                    return null
                }

                // Persist new tokens atomically.
                tokenStorage.saveTokens(
                    accessToken = body.accessToken,
                    refreshToken = body.refreshToken
                )

                // Retry original request with new access token.
                originalResponse.request.newBuilder()
                    .header("Authorization", "Bearer ${body.accessToken}")
                    .build()
            } else {
                // Refresh token expired or revoked (401/403 on refresh endpoint).
                tokenStorage.clearTokens()
                triggerLogout()
                null
            }
        } catch (e: Exception) {
            // Network error during refresh — do not clear tokens; let the user retry later.
            null
        }
    }

    private fun triggerLogout() {
        // Post a logout event on a shared event bus / StateFlow so the UI can navigate to the login screen.
        AuthEventBus.post(AuthEvent.SessionExpired)
    }

    private fun responseCount(response: Response): Int {
        var count = 1
        var prior = response.priorResponse
        while (prior != null) {
            count++
            prior = prior.priorResponse
        }
        return count
    }
}
```

### Proactive Token Expiry Check (Before Request)

Rather than waiting for a `401`, check expiry before the request leaves the device using an OkHttp `Interceptor`. This avoids unnecessary round-trips on a known-expired token.

```kotlin
import okhttp3.Interceptor
import okhttp3.Response
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class AuthInterceptor @Inject constructor(
    private val tokenStorage: TokenStorage
) : Interceptor {

    override fun intercept(chain: Interceptor.Chain): Response {
        val originalRequest = chain.request()

        // Skip auth header for public endpoints (login, register, refresh).
        if (originalRequest.header("No-Auth") != null) {
            return chain.proceed(originalRequest)
        }

        val token = tokenStorage.getAccessToken()
        val expiresAt = tokenStorage.getAccessTokenExpiry()

        // Add a 60-second buffer to avoid using a token that expires in transit.
        val isExpiredOrAboutToExpire = expiresAt != null && expiresAt - System.currentTimeMillis() < 60_000L

        return if (token != null && !isExpiredOrAboutToExpire) {
            val authenticatedRequest = originalRequest.newBuilder()
                .header("Authorization", "Bearer $token")
                .build()
            chain.proceed(authenticatedRequest)
        } else {
            // Token is expired or missing — proceed without header; Authenticator will handle the 401.
            chain.proceed(originalRequest)
        }
    }
}
```

### OkHttpClient Assembly

```kotlin
import okhttp3.OkHttpClient
import java.util.concurrent.TimeUnit

fun buildOkHttpClient(
    authInterceptor: AuthInterceptor,
    tokenAuthenticator: TokenAuthenticator,
    certificatePinner: okhttp3.CertificatePinner
): OkHttpClient {
    return OkHttpClient.Builder()
        .addInterceptor(authInterceptor)          // runs first — adds token to request
        .authenticator(tokenAuthenticator)        // runs on 401 — refreshes token and retries
        .certificatePinner(certificatePinner)     // validates certificate fingerprint
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .writeTimeout(30, TimeUnit.SECONDS)
        .build()
}
```

---

## SSL Pinning with OkHttp CertificatePinner

SSL pinning ensures the app only trusts a specific certificate (or its public key hash) for a given hostname, defeating man-in-the-middle attacks even if a rogue CA is trusted by the OS.

### Extracting the Pin

```bash
# Extract the SHA-256 SPKI fingerprint for a live server:
openssl s_client -connect api.example.com:443 -servername api.example.com 2>/dev/null \
  | openssl x509 -pubkey -noout \
  | openssl pkey -pubin -outform DER \
  | openssl dgst -sha256 -binary \
  | openssl base64
```

Always pin at least **two** certificates: the current leaf or intermediate certificate, and a backup (the next certificate you will rotate to). Shipping with a single pin and no backup risks locking all users out if the certificate rotates before you can ship an update.

### CertificatePinner Configuration

```kotlin
import okhttp3.CertificatePinner

fun buildCertificatePinner(): CertificatePinner {
    return CertificatePinner.Builder()
        // Pin the intermediate CA so leaf rotation does not break the app.
        .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=") // current intermediate
        .add("api.example.com", "sha256/BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=") // backup intermediate
        // Pin the CDN subdomain separately if it uses a different certificate chain.
        .add("cdn.example.com", "sha256/CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC=")
        .add("cdn.example.com", "sha256/DDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDDD=")
        .build()
}
```

### Handling Pinning Failures

A `SSLPeerUnverifiedException` is thrown when pinning fails. Catch it at the OkHttp call site or in a global interceptor and surface it as a user-visible security error — do not silently retry without the pin.

```kotlin
import okhttp3.Interceptor
import okhttp3.Response
import javax.net.ssl.SSLPeerUnverifiedException

class PinningFailureInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        return try {
            chain.proceed(chain.request())
        } catch (e: SSLPeerUnverifiedException) {
            // Log to your security monitoring platform (not a user-visible crash reporter).
            SecurityLogger.log("SSL pinning failure for ${chain.request().url}", e)
            throw e // Re-throw so the call site knows the request failed securely.
        }
    }
}
```

---

## Encrypted Token Storage with EncryptedSharedPreferences

Tokens stored in plain `SharedPreferences` are readable by any process with root access or a backup extraction. Use Jetpack Security's `EncryptedSharedPreferences`, which encrypts keys and values using AES-256-GCM backed by the Android Keystore.

```kotlin
import android.content.Context
import androidx.security.crypto.EncryptedSharedPreferences
import androidx.security.crypto.MasterKey
import javax.inject.Inject
import javax.inject.Singleton

@Singleton
class TokenStorage @Inject constructor(context: Context) {

    private val masterKey = MasterKey.Builder(context)
        .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
        // Require user authentication (biometric / PIN) to use this key on Android 9+.
        // Set to false if the app must function without unlocking.
        .setUserAuthenticationRequired(false)
        .build()

    private val prefs = EncryptedSharedPreferences.create(
        context,
        "secure_token_prefs",       // file name — stored in app's private data dir
        masterKey,
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
    )

    fun saveTokens(accessToken: String, refreshToken: String, expiresInSeconds: Long = 3600L) {
        prefs.edit()
            .putString(KEY_ACCESS_TOKEN, accessToken)
            .putString(KEY_REFRESH_TOKEN, refreshToken)
            .putLong(KEY_ACCESS_TOKEN_EXPIRY, System.currentTimeMillis() + expiresInSeconds * 1000L)
            .apply()
    }

    fun getAccessToken(): String? = prefs.getString(KEY_ACCESS_TOKEN, null)

    fun getRefreshToken(): String? = prefs.getString(KEY_REFRESH_TOKEN, null)

    fun getAccessTokenExpiry(): Long? {
        val expiry = prefs.getLong(KEY_ACCESS_TOKEN_EXPIRY, -1L)
        return if (expiry == -1L) null else expiry
    }

    fun clearTokens() {
        prefs.edit()
            .remove(KEY_ACCESS_TOKEN)
            .remove(KEY_REFRESH_TOKEN)
            .remove(KEY_ACCESS_TOKEN_EXPIRY)
            .apply()
    }

    fun isAccessTokenValid(): Boolean {
        val expiry = getAccessTokenExpiry() ?: return false
        return expiry - System.currentTimeMillis() > 60_000L // 60s buffer
    }

    companion object {
        private const val KEY_ACCESS_TOKEN = "access_token"
        private const val KEY_REFRESH_TOKEN = "refresh_token"
        private const val KEY_ACCESS_TOKEN_EXPIRY = "access_token_expiry"
    }
}
```

---

## Failure Scenarios

### Refresh Token Expired

The `/token/refresh` endpoint returns `401` or `403`. The `Authenticator` receives `null` back from the refresh call.

**Handling:**
1. Clear both tokens from `TokenStorage`.
2. Post a `SessionExpired` event to `AuthEventBus`.
3. The UI observes this event and navigates to the login screen.
4. Display a message: "Your session has expired. Please sign in again."

Do not attempt another refresh. Do not loop.

### Network Down During Refresh

An `IOException` is thrown before the refresh response is received. The original tokens remain valid (they have not been rotated yet).

**Handling:**
1. Return `null` from `authenticate()` — OkHttp propagates the original `401` to the call site.
2. Do not clear stored tokens.
3. The app shows a "No connection" error. When connectivity is restored, the next request triggers the Authenticator again, which finds valid stored tokens and performs the refresh successfully.

### Refresh Token Rotation Race (Two Devices)

If the user is logged in on two devices simultaneously and both refresh at nearly the same time, the server may rotate the refresh token twice. The second device's refresh attempt will fail because its refresh token was already consumed.

**Handling:** The server should implement a "grace period" where the previous refresh token remains valid for 30–60 seconds after rotation. On the client, treat a `400 invalid_grant` error the same as an expired refresh token: clear tokens and force login.

---

## Trade-Offs

### Certificate Pinning vs Certificate Transparency

| Dimension | Certificate Pinning | Certificate Transparency (CT) |
|---|---|---|
| **Protection against MITM** | Strong — rejects any non-pinned cert | Moderate — detects mis-issuance after the fact |
| **Rotation complexity** | High — must ship app update with new pin before cert rotates | None — certs are detected automatically |
| **Operational risk** | High — wrong pin = all users blocked | Low — no client-side config |
| **Dynamic cert rotation** | Breaks unless backup pins are set | No impact |
| **Recommendation** | Use for high-security apps (banking, healthcare) | Prefer for most consumer apps |

### Token Storage Options

| Option | Security | Availability | Notes |
|---|---|---|---|
| `SharedPreferences` (plain) | Low — readable via backup or root | Always available | Never use for tokens |
| `EncryptedSharedPreferences` | High — AES-256-GCM, Android Keystore | Available on API 23+ | Recommended default |
| Android Keystore (manual) | Highest — hardware-backed on API 28+ | Complex API | Use for critical secrets requiring biometric auth |
| In-memory only | Very high — not persisted | Lost on process death | Useful for refresh tokens in highly secure apps; requires re-login after kill |
| `AccountManager` | Medium — OS-managed | System service required | Suitable for OAuth tokens shared with other apps or system accounts |

### Access Token Lifetime

| Lifetime | Security | UX |
|---|---|---|
| Short (5–15 min) | Good — small exposure window if leaked | Frequent refreshes — slightly higher latency and server load |
| Long (1–24 hours) | Poor — leaked token is usable longer | Fewer refreshes |
| **Recommended** | **15 minutes** access token, **30-day sliding** refresh token | Balances security and smooth UX |
