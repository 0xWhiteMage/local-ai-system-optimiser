# Wave: entry 1686 (2026-12-24)

## 1686. moe residency competes with the file cache on constrained memory: increasing resident expert slots from 32 to 64 reduced misses 31 percent but LOWERED throughput by displacing useful file-cache pages — slotbank measurement — https://doi.org/10.2139/ssrn.7404578
- Grade: B+ (systematic measurement)
- Bucket: apple-silicon. Residency is zero-sum on unified memory: more wired experts mean less file cache, and the loss can exceed the gain — measured throughput DECREASING as residency increased. The optimum resident fraction is an interior point, not a maximum. Confirms the macgpu target's headroom-preservation design: aggressive wired limits backfire through the cache channel.
