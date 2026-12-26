# Wave: entry 3426 (2026-12-26)

## 3426. vllm wastes 38.2 percent of kv cache memory on average because it fails to free sliding-window-layer cache for tokens outside the window while workload-adaptive allocation wastes only 0.04 percent — measurement — https://arxiv.org/abs/2503.18292

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The engine memory-waste quantified: hybrid architectures break the uniform allocation assumption — a third of the kv budget is allocated-but-useless on sliding-window models. Memory pressure measurements on such models overstate true demand. Engine-level waste larger than most system-level savings.
