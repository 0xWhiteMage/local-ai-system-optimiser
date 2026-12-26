# Wave: entry 3232 (2026-12-26)

## 3232. colocated cpu work inflates vllm p99 ttft up to 139x and cuts throughput 3.8x: the mechanism is llc miss rate rising from 7 to 72 percent — measurement — https://arxiv.org/abs/2604.07609

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The strongest cpu-quietness measurement yet: host interference does not slow gpu kernels — it destroys the cpu-side serving path through cache eviction. Even moderate interference costs most of throughput while gpu metrics look idle. Validates system quietness as a first-order inference performance property with microarchitectural mechanism evidence.
