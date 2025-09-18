# Server-Driven UI (SDUI) Playbook

A production guide for building schema-driven mobile UI that the server controls without requiring app updates.

---

## Architecture Overview

In SDUI the server dictates what the UI looks like. The client is a dumb renderer: it fetches a JSON schema, looks up each component type in a local registry, and renders the matching widget or view. Business logic about layout, component ordering, and content lives on the server.

```
Server (API)
     │  JSON Schema Response
     ▼
Local Cache (ETag / TTL)
     │  Schema Object
     ▼
Schema Parser + Validator
     │  Typed Component Tree
     ▼
Component Registry
  ┌──┴────────────────┐
  │  type → Builder   │
  └──┬────────────────┘
     │  Rendered Widget/View
     ▼
UI Renderer
     │
     ├── Unknown component type → Placeholder widget
     └── Schema version too old → Cached fallback
```

---

## Sequence Diagram

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant Cache as Local Cache
    participant Server as SDUI Server
    participant Registry as Component Registry
    participant UI as UI Renderer

    App->>Cache: Check for valid cached schema (ETag + TTL)
    alt Cache hit and not stale
        Cache-->>App: Cached schema
    else Cache miss or stale
        App->>Server: GET /ui/home (If-None-Match: <etag>)
        alt Schema unchanged
            Server-->>App: 304 Not Modified
            App->>Cache: Extend TTL, keep existing schema
            Cache-->>App: Cached schema
        else Schema updated
            Server-->>App: 200 OK {schema, version, etag}
            App->>Cache: Store schema with new ETag and TTL
        end
    end

    App->>App: Parse JSON schema → Component tree

    loop For each component in tree
        App->>Registry: lookup(component.type)
        alt Component type known
            Registry-->>App: Builder function
            App->>UI: build(component.props) → Widget/View
        else Component type unknown
            Registry-->>App: null
            App->>UI: PlaceholderWidget(reason: "unknown_type")
        end
    end

    alt Schema version below app's min_supported_version
        App->>Cache: Load last known compatible schema
        Cache-->>App: Fallback schema
        App->>UI: Render fallback schema
        Note over App,UI: Show "Update available" nudge
    end
```

---

## Schema Versioning Strategy

### Schema Contract

Each schema response includes a `schema_version` and a `min_app_version` field:

```json
{
  "schema_version": "2024-11-01-v3",
  "min_app_version": "4.2.0",
  "components": [
    {
      "type": "hero_banner",
      "props": {
        "image_url": "https://cdn.example.com/hero.jpg",
        "title": "Welcome back",
        "cta": { "label": "Shop Now", "action": "navigate:/shop" }
      }
    },
    {
      "type": "product_carousel",
      "props": {
        "title": "Featured Products",
        "endpoint": "/api/products/featured",
        "max_items": 10
      }
    }
  ]
}
```

### Versioning Rules

1. **Additive changes** (new optional fields, new component types) are backward-compatible. No `min_app_version` bump required.
2. **Breaking changes** (renamed required fields, removed component types, changed prop types) require a `min_app_version` bump. Clients below that version receive the last compatible schema from cache.
3. The server maintains N-2 schema versions for backward compatibility (supports last three major app versions).

### Component Registry Versioning

Each component type includes a `version` field. The registry maps `(type, version)` to a builder, allowing a single app to support multiple versions of the same component type for gradual migration:

```kotlin
data class ComponentKey(val type: String, val version: Int = 1)

class ComponentRegistry {
    private val builders = mutableMapOf<ComponentKey, ComponentBuilder>()

    fun register(type: String, version: Int = 1, builder: ComponentBuilder) {
        builders[ComponentKey(type, version)] = builder
    }

    fun resolve(type: String, version: Int): ComponentBuilder? {
        // Exact version match first; fall back to the highest registered version ≤ requested.
        return builders[ComponentKey(type, version)]
            ?: builders.entries
                .filter { it.key.type == type && it.key.version <= version }
                .maxByOrNull { it.key.version }
                ?.value
    }
}
```

---

## Fallback Rendering

### Unknown Component Type

When the client encounters a component type it has no registered builder for (e.g., the server deployed a new type before the app update rolled out), render a placeholder rather than crashing.

```kotlin
// Kotlin / Android Compose
@Composable
fun UnknownComponentPlaceholder(type: String) {
    // In debug builds: show the component type name to aid development.
    // In release builds: show nothing, or a minimal spacer.
    if (BuildConfig.DEBUG) {
        Box(
            modifier = Modifier
                .fillMaxWidth()
                .height(48.dp)
                .background(Color(0xFFFFE0E0))
                .padding(8.dp),
            contentAlignment = Alignment.Center
        ) {
            Text(
                text = "Unknown component: $type",
                style = MaterialTheme.typography.labelSmall,
                color = Color.Red
            )
        }
    } else {
        Spacer(modifier = Modifier.height(0.dp))
    }
}
```

### Old Schema (Version Mismatch)

When the fetched schema's `min_app_version` exceeds the installed app version, the client cannot render it correctly. Strategy:

1. Load the last-cached schema that was compatible with the current app version.
2. Render that cached schema.
3. Display a non-blocking "Update available" banner below the content.
4. Log the version mismatch to analytics so the team can track rollout progress.

```kotlin
class SchemaVersionChecker @Inject constructor(
    private val appVersion: AppVersion,
    private val schemaCache: SchemaCache
) {
    fun resolveSchema(fetched: UiSchema): UiSchema {
        return if (appVersion.isAtLeast(fetched.minAppVersion)) {
            schemaCache.store(fetched)
            fetched
        } else {
            // App too old to render this schema — use last compatible cached schema.
            schemaCache.getLatestCompatible(appVersion.current) ?: fetched.asEmpty()
        }
    }
}
```

### Schema Parse Error

If JSON parsing fails (malformed JSON, missing required fields), fall back to the last valid cached schema. If no cache exists, render a static default layout defined in the app bundle. Never show a blank screen.

---

## Caching: ETag, TTL, and Stale-While-Revalidate

### ETag

The server returns an `ETag` header with every schema response. The client stores it and sends `If-None-Match: <etag>` on subsequent requests. If the schema has not changed, the server returns `304 Not Modified` with no body, saving bandwidth.

```kotlin
suspend fun fetchSchema(screenId: String): UiSchema {
    val cached = schemaCache.get(screenId)
    val request = Request.Builder()
        .url("$baseUrl/ui/$screenId")
        .apply {
            cached?.etag?.let { header("If-None-Match", it) }
        }
        .build()

    val response = httpClient.newCall(request).await()

    return when (response.code) {
        304 -> cached!!.schema  // unchanged — use cache
        200 -> {
            val schema = response.body!!.string().let { Json.decodeFromString<UiSchema>(it) }
            val etag = response.header("ETag")
            schemaCache.store(screenId, schema, etag, ttlSeconds = 300)
            schema
        }
        else -> cached?.schema ?: throw SduiException("Schema fetch failed: ${response.code}")
    }
}
```

### TTL and Stale-While-Revalidate

| Cache Policy | Behavior | Use Case |
|---|---|---|
| **TTL only** | Serve cache until TTL expires, then block for fresh fetch | Simple; causes latency spike on cache miss |
| **Stale-While-Revalidate** | Serve stale cache immediately, fetch fresh schema in background | No latency spike; content may lag by one TTL period |
| **ETag only** | Always fetch; skip body download if unchanged | Good for bandwidth; latency on every app open |
| **ETag + TTL** | Use cache within TTL; ETag-validate after TTL expires | Best balance — recommended |

Recommended TTL: 5 minutes for high-frequency screens (home feed), 1 hour for low-frequency screens (settings, onboarding).

---

## Component Registry Pattern (Kotlin + Jetpack Compose)

```kotlin
import androidx.compose.runtime.Composable
import kotlinx.serialization.json.JsonObject

// Builder function signature: takes a JSON props object, returns a Composable lambda.
typealias ComponentBuilder = @Composable (props: JsonObject) -> Unit

object ComponentRegistry {

    private val registry = mutableMapOf<String, ComponentBuilder>()

    fun register(type: String, builder: ComponentBuilder) {
        registry[type] = builder
    }

    fun resolve(type: String): ComponentBuilder? = registry[type]

    // Called once at app startup — typically from Application.onCreate or Hilt module.
    fun registerDefaults() {
        register("hero_banner") { props ->
            HeroBannerComponent(
                imageUrl = props["image_url"]?.jsonPrimitive?.content ?: "",
                title = props["title"]?.jsonPrimitive?.content ?: "",
                ctaLabel = props["cta"]?.jsonObject?.get("label")?.jsonPrimitive?.content ?: ""
            )
        }

        register("product_carousel") { props ->
            ProductCarouselComponent(
                title = props["title"]?.jsonPrimitive?.content ?: "",
                endpoint = props["endpoint"]?.jsonPrimitive?.content ?: "",
                maxItems = props["max_items"]?.jsonPrimitive?.int ?: 10
            )
        }

        register("text_block") { props ->
            TextBlockComponent(
                content = props["content"]?.jsonPrimitive?.content ?: "",
                style = props["style"]?.jsonPrimitive?.content ?: "body"
            )
        }

        register("divider") { _ ->
            DividerComponent()
        }
    }
}

// The top-level renderer iterates the component list and delegates to the registry.
@Composable
fun SduiScreen(schema: UiSchema) {
    LazyColumn {
        items(schema.components) { component ->
            val builder = ComponentRegistry.resolve(component.type)
            if (builder != null) {
                builder(component.props)
            } else {
                UnknownComponentPlaceholder(type = component.type)
            }
        }
    }
}
```

### Flutter Component Registry Pattern

```dart
// Flutter equivalent using a Map<String, WidgetBuilder>-style registry.
typedef SduiBuilder = Widget Function(Map<String, dynamic> props);

class ComponentRegistry {
  static final Map<String, SduiBuilder> _registry = {};

  static void register(String type, SduiBuilder builder) {
    _registry[type] = builder;
  }

  static Widget build(String type, Map<String, dynamic> props) {
    final builder = _registry[type];
    if (builder == null) {
      return kDebugMode
          ? _debugPlaceholder(type)
          : const SizedBox.shrink();
    }
    return builder(props);
  }

  static Widget _debugPlaceholder(String type) {
    return Container(
      color: Colors.red.shade100,
      height: 48,
      alignment: Alignment.center,
      child: Text('Unknown: $type', style: const TextStyle(color: Colors.red)),
    );
  }

  static void registerDefaults() {
    register('hero_banner', (props) => HeroBannerWidget(props: props));
    register('product_carousel', (props) => ProductCarouselWidget(props: props));
    register('text_block', (props) => TextBlockWidget(props: props));
    register('divider', (_) => const Divider());
  }
}

// Renderer widget:
class SduiScreen extends StatelessWidget {
  final UiSchema schema;
  const SduiScreen({super.key, required this.schema});

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: schema.components.length,
      itemBuilder: (context, index) {
        final component = schema.components[index];
        return ComponentRegistry.build(component.type, component.props);
      },
    );
  }
}
```

---

## Failure Scenarios

### Schema Parse Error

The server returns malformed JSON or a schema that is missing required fields.

**Handling:**
1. Catch `JsonDecodingException` / `SerializationException` at the parse boundary.
2. Load the last valid cached schema for this screen.
3. If no cache exists, render a static "default" layout from the app bundle (hardcoded fallback).
4. Log the parse failure with the raw response body (truncated) to your error tracking platform.
5. Never let a parse error propagate to a crash.

### Missing Component Type

The server includes a component type (`new_feature_card`) that this app version does not have registered.

**Handling:**
1. `ComponentRegistry.resolve()` returns `null`.
2. Render `UnknownComponentPlaceholder`.
3. The user sees a blank space or spacer — not a crash.
4. Log the unknown type to analytics to track how widely the new type is needed before shipping the app update.

### Version Mismatch

The schema's `min_app_version` is `5.0.0` but the installed app is `4.9.0`.

**Handling:**
1. Do not render the new schema.
2. Load the most recent compatible schema from cache.
3. Show a dismissible "Update available" banner.
4. After the user updates and restarts, fetch the new schema and render normally.

---

## Trade-Offs Table

| Dimension | SDUI | Feature Flags | Native Code |
|---|---|---|---|
| **Release cycle** | Server-side — instant, no store review | Server-side — instant | Requires app release + store review |
| **UI flexibility** | High — full layout control from server | Low — flag gates show/hide but doesn't reshape layout | Highest — no constraints |
| **Offline support** | Medium — cached schema; can't update offline | High — flag cached locally | High — bundled in app |
| **Personalization** | High — different schema per user/segment | Medium — flag targeting by cohort | Low — same code for all |
| **A/B testing** | Native — server serves different schemas | Native — flag evaluates differently per bucket | Requires separate instrumentation |
| **Developer complexity** | High — registry, versioning, fallback, caching | Low | Low |
| **Rendering performance** | Slightly lower — extra parsing layer | Same as native | Optimal |
| **Debuggability** | Harder — UI state lives on server | Easy — flag state is local | Easy — code is local |
| **Best suited for** | Marketing screens, promotions, home feed | Feature gating, gradual rollout, kill switches | Core product features, complex interactions |
