# Wave: entry 3773 (2026-12-26)

## 3773. llm inference power consumption exhibits two distinct phases per iteration: spikes during prefill and idle dips during decode — creating power management headroom invisible in averages — measurement — https://x.yst.com.cn/en-us/research/wp-content/uploads/2024/03/GPU_Power_ASPLOS_24.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: power-thermal. The power-phase structure documented at asplos: decode memory-bound phases draw far below peak while prefill spikes — average power conceals the structure so power management keyed to averages mistargets. Power supply oversubscription opportunities exist precisely because decode-dominated workloads rarely approach tdp. Power infrastructure planning can exploit phase structure.
