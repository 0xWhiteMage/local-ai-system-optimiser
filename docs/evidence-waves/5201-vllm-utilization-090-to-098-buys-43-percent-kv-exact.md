# Wave: entry 5201 (2026-12-26)

## 5201. raising vllm memory utilization from 0.90 to 0.98 buys 43 percent more kv tokens but 0.99 crashes in sampler warmup making the viable ceiling sharp — measurement — https://scaleops.com/blog/vllm-kubernetes/

- Grade: B+ (controlled measurement)
- Bucket: serving-evidence. The utilization sweep exact: kv capacity scales with utilization until startup peak memory kills the engine making the ceiling measurable — measured.
