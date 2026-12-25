# Wave: entry 1955 (2026-12-25)

## 1955. epp power-performance tradeoff is load-dependent: power-saving epp raises tail latency under heavy load but is advantageous at low load — dynamic adjustment beats any static value — ebpf-governor measurement on epyc — https://dl.acm.org/doi/pdf/10.1145/3797905.3800518
- Grade: A- (controlled measurement, triton inference server among workloads)
- Bucket: cpu-frequency. Directly measured on inference serving: the right epp value depends on the load level — static epp choices sacrifice either power (always-performance) or tail latency (always-power-save under load). Dynamic qos-aware adjustment outperforms every static setting. Confirms cppcepp's correct placement in experimental: the optimum is a moving target even on one machine, so user measurement must decide. A static default would be wrong half the time by construction.
