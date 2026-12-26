# Wave: entry 3352 (2026-12-26)

## 3352. kv-cache-aware routing improves hit rates 7-51 percentage points and reduces p95 ttft 11-43 percent while lowering peak gpu memory 3-13 points on kubernetes serving — measurement — https://doi.org/10.1109/eitce70137.2026.11634378

- Grade: B+ (controlled measurement)
- Bucket: serving. The routing-locality payoff quantified: where a request lands determines what it must recompute — cluster-level cache affinity is nearly as valuable as the cache itself. Power-of-two-choices hashing reconciles affinity with balance. Routing is a serving-performance layer as important as the engine.
