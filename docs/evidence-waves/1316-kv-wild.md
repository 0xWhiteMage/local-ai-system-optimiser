# Wave: entry 1316 (2026-12-24)

## 1316. production kv-cache workloads break lru: multi-turn requests evicted by single-turn floods; workload-aware eviction gains up to 52 percent qttft — kvcache in the wild — https://www.usenix.org/conference/atc25/presentation/wang-jiahao
- Grade: A (peer-reviewed, two weeks of production traces from a large cloud provider)
- Bucket: kv-cache. The first production KV-cache workload characterization: LRU fails because multi-turn conversations have longer reuse gaps than single-turn floods — so exactly the valuable entries get evicted. A workload-aware policy improves hit rate 2.5-24.6% and cuts queued TTFT up to 52%, with the largest gains at constrained cache capacity. Eviction policy is a first-order serving performance lever invisible in synthetic benchmarks.
