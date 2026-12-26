# Wave: entry 3496 (2026-12-26)

## 3496. damon access monitoring costs about 3 percent execution time and 1.4 percent of one cpu while achieving over 90 percent accuracy versus actual access counts: hotness telemetry is cheap enough for continuous use — measurement — https://doi.org/10.18420/btw2025-12

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The access-monitoring economics quantified: continuous per-region hotness telemetry costs single-digit overhead — the accuracy overhead tradeoff is favorable enough that cold memory identification need not be episodic. Supports tiering and tiering-adjacent detection as always-on rather than sampled. The kernel primitive exists upstream.
