# Wave: entry 1440 (2026-12-24)

## 1440. hardware-managed p-states react in hundreds of nanoseconds but lose all application-level insight: the hwp tradeoff documented — ebpf governor analysis — https://dl.acm.org/doi/10.1145/3797905.3800518
- Grade: A (peer-reviewed systems analysis)
- Bucket: frequency-scaling. HWP's fundamental tradeoff: hardware frequency selection reacts 1000x faster than software governors (nanoseconds vs milliseconds) using thermal/voltage headroom invisible to the OS — but decides blind, using hardware counters without any application-level QoS knowledge. EPP/EPB hints are the only steering mechanism. Corroborates the cppcepp experimental target's design space exactly.
