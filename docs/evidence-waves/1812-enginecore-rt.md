# Wave: entry 1812 (2026-12-25)

## 1812. enginecore-targeted real-time scheduling outperforms generic os protections for llm serving: promoting only the runtime-identified engine thread to sched_fifo beats nice, cgroup weights, and numa isolation — co-location mitigation measurement — https://arxiv.org/abs/2609.05425
- Grade: A- (systematic comparison across engines/models)
- Bucket: scheduling. Direct validation of the protect target's design philosophy: protection must be precisely targeted at the serving-critical thread, not applied as blanket priority or cgroup policy. Generic OS protections measurably underperform surgical ones — breadth is not protection. NUMA isolation of the interferer to the remote socket is a complementary axis (gpu-local placement).
