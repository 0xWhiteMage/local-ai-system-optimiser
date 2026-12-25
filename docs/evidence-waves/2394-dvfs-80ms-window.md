# Wave: entry 2394 (2026-12-25)

## 2394. gpu dvfs reacts to an 80ms workload-history window not the current kernel: frequency lags transitions by tens of milliseconds on consumer cards — datacenter cards shift immediately — systematic measurement — https://arxiv.org/html/2607.08307v1
- Grade: A- (systematic measurement)
- Bucket: power-management. The dvfs lag mechanism quantified: frequency decisions on consumer gpus are windowed at 20ms intervals responding to roughly 80ms of history, so bursty workloads pay transition penalties repeatedly. Inference alternates prefill and decode phases whose optimal frequencies differ — the gpu is always catching up. Static clock configuration eliminates the lag cost entirely, which is part of why locking measures well beyond its nominal efficiency effect.
