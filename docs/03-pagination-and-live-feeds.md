# 03. Cursor Pagination & Live Streams

- **Why Cursor Over Offset:** `LIMIT/OFFSET` drifts and duplicates items when new rows insert at the top of a live feed. Keyset/cursor pagination (`WHERE created_at < :cursor ORDER BY created_at DESC LIMIT :pageSize`) stays `O(log n)` with an index.
- **High-Throughput WebSockets:** Merge incoming price ticks into a `ConcurrentHashMap<Symbol, Quote>` (`O(1)` per update), collect on UI with `Flow.conflate()`, and render charts from bounded `RingBuffer<Point>` (`O(k)` memory).
