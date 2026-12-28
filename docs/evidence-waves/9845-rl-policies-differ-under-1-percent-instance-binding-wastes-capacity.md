# Wave: entry 9845 (2026-12-26)

## 9845. CoRoll asynchronous-RL measurement across 2B-8B models on 8-64 GPUs: consecutive RL policies differ in less than 1% of BF16 weight bytes, yet serving engines bind each rollout instance to one policy version at a time — forcing systems either to interrupt unfinished trajectories and rebuild KV caches or to isolate versions on separate instances, stranding idle batch slots in shrinking long-tail batches. Policy consistency is required per trajectory, not per instance: chaining sparse updates from a dense anchor reconstructs each version exactly, batching trajectories from multiple versions while keeping each on its bound policy, for up to 2.90x throughput and 24% less wall-clock to peak reward. Resource isolation granularity should track the consistency requirement, not the implementation convenience — the binding was an artifact, and the 1% delta made it measurable. https://arxiv.org/abs/2612.16393

- Grade: A-
- Bucket: memory-hierarchy
