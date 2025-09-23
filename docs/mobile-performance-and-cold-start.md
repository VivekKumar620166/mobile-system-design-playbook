# Mobile Performance and Cold Start Profiling Playbook

A production guide for reducing cold start time, eliminating memory leaks, fixing frame drops, and tracking the right performance metrics on Android and Flutter.

---

## Cold Start Phases

A cold start occurs when the app process is not in memory. The OS must fork the process, load the DEX/AOT bytecode, initialize the Application class, create the first Activity, and render the first frame. Each phase adds measurable latency.

```
Process fork
    │
    ▼
Application.onCreate()          ← heaviest initialization risk
    │
    ▼
Activity.onCreate()             ← inflate layout, observe ViewModels
    │
    ▼
Activity.onStart() / onResume()
    │
    ▼
First frame drawn (TTID)        ← reportFullyDrawn() marks TTFD
    │
    ▼
Content fully loaded (TTFD)     ← async data loaded and displayed
```

**TTID (Time to Initial Display):** Time until the first frame is drawn — the system measures this automatically and logs it to Logcat as `Displayed`.

**TTFD (Time to Full Display):** Time until all async content is loaded and shown. Call `Activity.reportFullyDrawn()` (or `ReportDrawn` in Compose) after the last piece of async data renders.

---

## Cold Start Timeline Diagram

```mermaid
gantt
    title Android Cold Start Timeline
    dateFormat  x
    axisFormat  %Lms

    section Process
    Fork process           : 0, 50

    section Application
    Application.onCreate() : 50, 350
    DI graph construction  : 80, 280
    SDK initializations    : 280, 350

    section Activity
    Activity.onCreate()    : 350, 500
    Layout inflation       : 360, 430
    ViewModel init         : 430, 500

    section Rendering
    First frame (TTID)     : 500, 520
    Async data fetch       : 520, 950
    Content displayed (TTFD): 950, 980
```

**Measurement points:**

| Point | How to measure |
|---|---|
| `Application.onCreate()` start | `System.currentTimeMillis()` at method entry |
| `Application.onCreate()` end | `System.currentTimeMillis()` at method exit; log the delta |
| First frame (TTID) | Logcat: `Displayed com.example/.MainActivity: +520ms` |
| Full display (TTFD) | Call `reportFullyDrawn()` after last async render |
| Systrace / Perfetto | `android.os.Trace.beginSection("MyWork")` / `endSection()` |

---

## Memory Leaks: Common Patterns and Fixes

### 1. Static Reference to Context

**Problem:**

```kotlin
// BAD: MyManager holds a static reference to an Activity context.
object MyManager {
    var context: Context? = null  // Activity leaks through this reference

    fun init(ctx: Context) {
        context = ctx
    }
}
```

If `MyManager` outlives the `Activity` (which singletons always do), the Activity and its entire view hierarchy cannot be garbage-collected.

**Fix:** Use `ApplicationContext` for singletons, never an `Activity` context.

```kotlin
object MyManager {
    private lateinit var appContext: Context

    fun init(ctx: Context) {
        appContext = ctx.applicationContext  // Safe — lives as long as the app process
    }
}
```

### 2. Inner Class (Non-Static Handler / Runnable) Leak

**Problem:**

```kotlin
// BAD: Anonymous Runnable captures an implicit reference to the enclosing Activity.
class MyActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())

    override fun onStart() {
        super.onStart()
        handler.postDelayed({
            updateUI()  // `this` (MyActivity) is captured implicitly
        }, 10_000)
    }
}
```

If the Activity is finished before the 10-second delay, the runnable holds a reference to the destroyed Activity.

**Fix:** Cancel pending callbacks in `onStop` / `onDestroy`, or use `WeakReference`.

```kotlin
class MyActivity : AppCompatActivity() {
    private val handler = Handler(Looper.getMainLooper())
    private val updateRunnable = Runnable { updateUI() }

    override fun onStart() {
        super.onStart()
        handler.postDelayed(updateRunnable, 10_000)
    }

    override fun onStop() {
        super.onStop()
        handler.removeCallbacks(updateRunnable)  // Always remove pending callbacks
    }
}
```

Better: replace `Handler.postDelayed` with a `ViewModel` + `viewModelScope.launch { delay(...) }`. The ViewModel survives configuration changes and scopes the coroutine to the ViewModel's lifecycle.

### 3. LiveData / Flow Observer Leak

**Problem:**

```kotlin
// BAD: Observing LiveData in a Fragment without viewLifecycleOwner.
// If the Fragment's view is destroyed (back stack) but the Fragment is still alive,
// the observer continues running and may try to update destroyed views.
class MyFragment : Fragment() {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        viewModel.data.observe(this) { data ->  // 'this' = Fragment — lives longer than its view
            binding.textView.text = data
        }
    }
}
```

**Fix:** Use `viewLifecycleOwner` to scope the observer to the view's lifecycle.

```kotlin
class MyFragment : Fragment() {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        // viewLifecycleOwner is destroyed when the Fragment's view is destroyed.
        viewModel.data.observe(viewLifecycleOwner) { data ->
            binding.textView.text = data
        }
    }
}
```

For Kotlin Flow, use `viewLifecycleOwner.lifecycleScope.launch` with `repeatOnLifecycle(Lifecycle.State.STARTED)`:

```kotlin
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.dataFlow.collect { data ->
            binding.textView.text = data
        }
    }
}
```

### Detecting Memory Leaks

- **LeakCanary:** Add to debug dependencies. It automatically detects and reports Activity/Fragment/ViewModel leaks with a stack trace pointing to the retention root.
- **Android Studio Memory Profiler:** Capture a heap dump, filter by your package name, look for instances that should have been collected.
- **Firebase Performance / Crashlytics:** Monitor `OutOfMemoryError` rates in production as a lagging indicator.

---

## Frame Drops

### Target

- **60 fps:** 16.67 ms per frame budget.
- **90/120 fps:** 11.11 ms / 8.33 ms. High-refresh-rate devices require proportionally less work per frame.

### Choreographer

Android's `Choreographer` drives the render pipeline. It fires a VSYNC callback every frame. If your main-thread work takes longer than the frame budget, `Choreographer` skips a callback — producing a jank frame.

**Detection in production:** Monitor `Choreographer` frame skips via `FrameMetricsAggregator` (API 24+) or `Window.OnFrameMetricsAvailableListener`.

```kotlin
class MainActivity : AppCompatActivity() {
    private val frameMetricsAggregator = FrameMetricsAggregator(FrameMetricsAggregator.TOTAL_DURATION)

    override fun onResume() {
        super.onResume()
        frameMetricsAggregator.add(this)
    }

    override fun onPause() {
        super.onPause()
        val metrics = frameMetricsAggregator.remove(this)
        val histogram = metrics?.get(FrameMetricsAggregator.TOTAL_INDEX)

        var slowFrameCount = 0
        var frozenFrameCount = 0

        histogram?.let {
            for (i in 17..700) {
                val count = it[i] ?: 0
                if (i in 17..700) slowFrameCount += count
                if (i >= 700) frozenFrameCount += count
            }
        }

        // Report to your analytics/metrics backend.
        Analytics.record("slow_frames", slowFrameCount.toLong())
        Analytics.record("frozen_frames", frozenFrameCount.toLong())
    }
}
```

### Systrace / Perfetto

Capture a system-level trace:

```bash
# Capture 10 seconds of trace data:
adb shell perfetto \
  -c - --txt \
  -o /data/misc/perfetto-traces/trace.pftrace \
<<EOF
buffers: { size_kb: 63488 fill_policy: RING_BUFFER }
data_sources: { config { name: "linux.ftrace" ftrace_config {
  ftrace_events: "sched/sched_switch"
  ftrace_events: "power/suspend_resume"
  atrace_categories: "gfx"
  atrace_categories: "view"
  atrace_categories: "am"
  atrace_apps: "com.example.app"
} } }
duration_ms: 10000
EOF

adb pull /data/misc/perfetto-traces/trace.pftrace .
# Open in https://ui.perfetto.dev
```

Look for:
- Long slices on the main thread (> 16ms between VSYNC callbacks).
- `measure` and `layout` passes taking > 5ms (indicates deep/complex view hierarchies).
- RenderThread stalls.
- Binder transactions blocking the main thread.

### Overdraw Detection

Enable overdraw visualization: **Developer Options → Debug GPU Overdraw → Show overdraw areas**.

- **1x overdraw (blue):** Acceptable.
- **2x overdraw (green):** Investigate.
- **3x+ overdraw (red):** Fix immediately — the GPU is drawing the same pixel 3+ times per frame.

**Common causes:** overlapping backgrounds in nested layouts, `setBackground()` on a view whose parent already has a background, `WindowBackground` + Activity background + Fragment background stacking.

**Fix pattern:** Remove redundant backgrounds. Set the Window background to `null` if the Activity root view covers it completely:
```xml
<!-- In your Activity theme -->
<item name="android:windowBackground">@null</item>
```

---

## Startup Profiling with App Startup Library

The [Jetpack App Startup](https://developer.android.com/topic/libraries/app-startup) library provides a single `ContentProvider` that initializes all registered components, replacing the pattern of each SDK registering its own `ContentProvider` (which inflates startup time by ~20ms per provider).

### Deferred Initialization Pattern

```kotlin
import androidx.startup.AppInitializer
import androidx.startup.Initializer
import android.content.Context

// Eager initializer — runs at app startup via App Startup library.
class AnalyticsInitializer : Initializer<AnalyticsSdk> {
    override fun create(context: Context): AnalyticsSdk {
        // Lightweight init only — do not make network calls here.
        return AnalyticsSdk.init(context.applicationContext)
    }

    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}

// Heavy SDK that should NOT run at startup — initialized lazily on first use.
class HeavyImageProcessingInitializer : Initializer<ImageProcessingSdk> {
    override fun create(context: Context): ImageProcessingSdk {
        return ImageProcessingSdk.init(context.applicationContext)
    }

    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}
```

```xml
<!-- AndroidManifest.xml — disable auto-init for the heavy SDK -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">

    <!-- Analytics: auto-init at startup -->
    <meta-data
        android:name="com.example.AnalyticsInitializer"
        android:value="androidx.startup" />

    <!-- Heavy SDK: manual init — disabled from auto-startup -->
    <meta-data
        android:name="com.example.HeavyImageProcessingInitializer"
        android:value="androidx.startup"
        tools:node="remove" />
</provider>
```

### Lazy Inject Heavy Dependencies (Hilt / Dagger)

```kotlin
import dagger.Lazy
import javax.inject.Inject

class ImageFeatureViewModel @Inject constructor(
    // Lazy<T> defers construction of HeavyImageProcessor until first access.
    // The dependency graph is built eagerly, but the object itself is not constructed until get() is called.
    private val heavyProcessor: Lazy<HeavyImageProcessor>
) : ViewModel() {

    fun processImage(uri: Uri) {
        viewModelScope.launch(Dispatchers.Default) {
            // heavyProcessor.get() is called here, on first use, not at ViewModel construction.
            val result = heavyProcessor.get().process(uri)
            _uiState.value = UiState.Success(result)
        }
    }
}
```

### App.onCreate() — Defer Non-Critical Work

```kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        // CRITICAL PATH — must happen synchronously before first Activity renders:
        DaggerAppComponent.factory().create(this).inject(this)

        // NON-CRITICAL — defer to after the first frame is drawn:
        MainScope().launch {
            // Yield one frame so the first Activity can start rendering.
            withContext(Dispatchers.Main) {
                window?.decorView?.post {
                    initNonCriticalSdks()
                }
            }
        }
    }

    private fun initNonCriticalSdks() {
        // These run after the first frame — invisible to cold start TTID.
        CrashReporter.init(this)
        RemoteConfigManager.init(this)
        PushNotificationSdk.init(this)
    }
}
```

---

## Flutter Performance: Timeline and Isolates

### dart:developer Timeline

```dart
import 'dart:developer' as developer;

Future<void> loadDashboardData() async {
  developer.Timeline.startSync('LoadDashboardData');

  try {
    developer.Timeline.startSync('FetchUserProfile');
    final profile = await userRepository.fetchProfile();
    developer.Timeline.finishSync();

    developer.Timeline.startSync('FetchFeedItems');
    final feed = await feedRepository.fetchFeed();
    developer.Timeline.finishSync();

    emit(DashboardLoaded(profile: profile, feed: feed));
  } finally {
    developer.Timeline.finishSync(); // Always finish, even on error
  }
}
```

View the timeline in Flutter DevTools: **Performance tab → Timeline Events**.

### Isolate.run for Heavy Work

UI-blocking computation (JSON parsing, image processing, text search) should run in a separate `Isolate` to keep the main isolate at 60 fps.

```dart
import 'dart:isolate';

// Parse a large JSON payload off the main isolate.
Future<List<ProductModel>> parseProductsInBackground(String jsonString) async {
  return Isolate.run(() {
    // This lambda runs in a fresh isolate — no shared memory with main.
    final decoded = jsonDecode(jsonString) as List<dynamic>;
    return decoded
        .map((item) => ProductModel.fromJson(item as Map<String, dynamic>))
        .toList();
  });
}

// Usage in a BLoC or Cubit:
Future<void> loadProducts() async {
  emit(ProductsLoading());
  try {
    final rawJson = await apiClient.fetchProductsJson();
    final products = await parseProductsInBackground(rawJson); // non-blocking
    emit(ProductsLoaded(products));
  } catch (e) {
    emit(ProductsError(e.toString()));
  }
}
```

### Flutter Startup: Deferred Components

For large apps, use [Flutter Deferred Components](https://docs.flutter.dev/perf/deferred-components) to defer loading of rarely-accessed features until they are needed:

```dart
import 'package:flutter/foundation.dart';
import 'heavy_feature.dart' deferred as heavyFeature;

Future<void> navigateToHeavyFeature(BuildContext context) async {
  // Load the deferred library on demand — not at app startup.
  await heavyFeature.loadLibrary();
  if (context.mounted) {
    Navigator.push(context, MaterialPageRoute(
      builder: (_) => heavyFeature.HeavyFeaturePage(),
    ));
  }
}
```

---

## Key Metrics

| Metric | Description | Target | How to Measure |
|---|---|---|---|
| **TTID** (Time to Initial Display) | First frame rendered | < 500ms cold start | Logcat `Displayed` tag; `adb shell am start -W` |
| **TTFD** (Time to Full Display) | All async content displayed | < 1000ms cold start | `Activity.reportFullyDrawn()`; Perfetto |
| **ANR Rate** | % of sessions with an Application Not Responding dialog | < 0.1% | Firebase Performance, Play Console |
| **Jank Rate** | % of frames that miss the VSYNC deadline | < 0.1% | `FrameMetricsAggregator`; Perfetto |
| **Slow Frame Count** | Frames > 16ms on main thread | < 1% of total frames | `FrameMetricsAggregator` |
| **Frozen Frame Count** | Frames > 700ms (user-perceptible stutter) | 0 | `FrameMetricsAggregator`; Play Console |
| **Memory PSS** | Proportional Set Size — app's memory footprint | Varies by device tier | Android Studio Memory Profiler; `dumpsys meminfo` |
| **OOM Crash Rate** | `OutOfMemoryError` in production | < 0.01% | Crashlytics |
| **Flutter Frame Build Time** | Time to build a single frame in Flutter | < 8ms (120fps target) | Flutter DevTools → Performance |

---

## Trade-Offs: Eager vs Lazy Initialization

| Dimension | Eager Initialization | Lazy Initialization |
|---|---|---|
| **Cold start TTID** | Slower — everything runs before first frame | Faster — only critical path runs |
| **First-use latency** | None — SDK is ready immediately | Slight latency on first call while SDK initializes |
| **Crash surface on startup** | High — any SDK crash blocks the app | Lower — SDK crash only affects the feature that triggered init |
| **Memory at startup** | Higher — all SDKs allocate immediately | Lower — allocations spread over session |
| **Developer experience** | Simple — always-ready dependencies | Requires care to avoid "not initialized" bugs |
| **Recommendation** | Use for DI container, crash reporter, auth | Use for analytics, image loading, remote config, ML models |

**Rule of thumb:** Everything that must be ready before the first Activity renders goes in the critical path. Everything else defers with `postDelayed(0)` or the App Startup library.
