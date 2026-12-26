# Wave: entry 3141 (2026-12-26)

## 3141. the menu idle governor saves power at the cost of tail latency making it inappropriate for latency-critical datacenter applications: prediction errors force shallow states or deep-state exit penalties — measurement — https://doi.org/10.1145/3343737.3343740

- Grade: A (peer-reviewed measurement)
- Bucket: cpu-frequency. The idle-side of the frequency tradeoff documented: power management on idle cores imposes wake latency penalties on the next request — the bursty-inference frequency problem has a mirror image in idle-state selection. Both directions of the power-latency trade are prediction problems the kernel solves imperfectly. Supports cpugov experimental tiering.
