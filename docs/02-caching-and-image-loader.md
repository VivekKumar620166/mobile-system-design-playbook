# 02. Multi-Tier Caching (LRU + SWR) & Image Loader

## Layers
1. **L1 Memory Cache:** Bounded `LruCache<Key, Bitmap/Model>` sized by percentage of available JVM heap (`maxMemory / 8`) for `O(1)` lookup without OOM.
2. **L2 Disk Cache (SWR):** Store serialized JSON/bytes + `cachedAt` timestamp. Serve cached payload immediately while triggering background refresh when `now - cachedAt >= ttl`.
3. **Decode Pipeline:** Downsample images via `inSampleSize` matching target `ImageView`/Compose bounds before allocating `Bitmap` pixels.
