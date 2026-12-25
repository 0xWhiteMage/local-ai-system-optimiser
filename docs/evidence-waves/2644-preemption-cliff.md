# Wave: entry 2644 (2026-12-25)

## 2644. the preemption cliff: kv cache saturation forces scheduler thrashing, preempted requests fall back to full recompute destroying tail latency — analytical kv sizing insufficient under dynamic workloads — measurement — https://arxiv.org/abs/2605.19775
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The serving memory cliff mechanized: when kv fills memory the scheduler preempts and recomputation costs cascade — capacity planning must hold headroom below saturation, not merely avoid oom. Analytical estimates fail because fragmentation and scheduling effects consume margin. Validates the capacity cliff evidence with mechanism — memory headroom is latency insurance quantified.
