# Wave: entry 3044 (2026-12-26)

## 3044. moe expert streaming from nvme faces a 50x bandwidth shortfall: usable 10 tok/s needs 120 gb/s to weights while the ssd delivers 2.4 — no software removes the gap — pre-registered measurement — https://arxiv.org/html/2608.18261

- Grade: A- (pre-registered measurement study)
- Bucket: storage-io. The offload arithmetic made explicit: bytes-per-token divided into device bandwidth is the hard ceiling, and moe streaming amplifies bytes per token — sparsity saves compute but costs bandwidth. The first-principles model predicted measured throughput within 6 percent. Storage-class offload is capacity expansion at a strict speed cost set by device physics, not implementation.
