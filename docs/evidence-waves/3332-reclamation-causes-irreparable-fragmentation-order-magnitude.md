# Wave: entry 3332 (2026-12-26)

## 3332. memory reclamation triggered by pressure is a major fragmentation source breaking homogeneous regions irreparably even when a quarter of memory is periodically freed — measurement — https://arxiv.org/pdf/2401.03523

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fragmentation mechanism nailed: pressure causes reclaim causes fragmentation causes worse pressure — a self-reinforcing cycle that freeing memory cannot repair because freed pages go to file cache scattered. Machines never fully utilized retain homogeneity; idle machines do not fragment. Confirms free memory is the single most important contiguity factor — the headroom-design validation at the allocator level.
