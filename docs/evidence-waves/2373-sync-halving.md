# Wave: entry 2373 (2026-12-25)

## 2373. halving sync points reduces allreduce latency 46 percent across interconnect speeds: sync-point count is the lever not just bandwidth — measurement — https://arxiv.org/html/2502.20727v3
- Grade: A- (controlled measurement)
- Bucket: distributed. The tp communication structure matters more than raw bandwidth: reducing synchronization frequency wins across both fast and slow interconnects. Latency-dominated communication means round-trip count trumps bytes. Another instance of small-message protocol costs dominating — matches the ring-allreduce-wrong-for-inference evidence.
