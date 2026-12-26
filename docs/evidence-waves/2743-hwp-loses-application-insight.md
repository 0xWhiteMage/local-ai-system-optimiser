# Wave: entry 2743 (2026-12-26)

## 2743. hardware managed pstates react in hundreds of nanoseconds but decide using hardware-visible counters only — losing kernel and application-level qos insight — ebpf governor analysis — https://dl.acm.org/doi/pdf/10.1145/3797905.3800518

- Grade: A- (peer-reviewed analysis)
- Bucket: cpufreq. The hwp tradeoff stated cleanly: hardware frequency control is fast and power-aware but blind to what the work is — it cannot distinguish latency-critical bursts from background batch, while software control knows but reacts too slowly. Epp hints are the only bridge, and they are static. This is the structural reason no governor configuration is universal: the information and the speed live in different layers, and neither shipping layer has both.
