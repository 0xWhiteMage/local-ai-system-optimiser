# Wave: entry 2146 (2026-12-25)

## 2146. apple iogpu kernel panic recurs even with kv bounds in place: continuous batching mid-batch admission is a second trigger path — 9 panics in 6 days across reports — operator evidence — https://github.com/ml-explore/mlx-lm/issues/1666
- Grade: A- (multiple corroborating operator reports)
- Bucket: apple-platform. The panic surface is wider than memory bounds: bounding wired memory doesn't close the hole — concurrent admission patterns trigger the same refcount underflow. Apple's iogpu memory management has a correctness bug mlx reliably triggers; no user-space configuration fully mitigates. Hardens the macgpu case: headroom is necessary but not sufficient — the platform itself is fragile under serving memory patterns.
