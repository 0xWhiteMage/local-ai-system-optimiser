# Wave: entry 1990 (2026-12-25)

## 1990. governor choice moves batch compute runtime 14 percent: schedutil fastest, powersave slowest but lowest energy — controlled five-governor measurement — https://doi.org/10.1117/12.3121320
- Grade: B+ (controlled measurement)
- Bucket: frequency-power. Cross-workload replication that governors matter: 14% runtime spread and inverse energy ordering on batch preprocessing. Notably schedutil beat performance here — opposite of the inference serving evidence where powersave doubled ttft. The contradiction is the point: optimal governor is workload-shaped (steady batch versus bursty interactive). No universal governor exists — the exact hardware-dependent shape that keeps cpugov experimental.
