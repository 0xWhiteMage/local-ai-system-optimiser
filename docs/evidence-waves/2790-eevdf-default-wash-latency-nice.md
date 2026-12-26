# Wave: entry 2790 (2026-12-26)

## 2790. eevdf first look: default tuning a wash on tails for service workloads, latency_nice flag is the real improvement — regressions concentrate in interactive-versus-batch mixes — controlled measurement — https://taillatency.net/posts/eevdf-first-look.html

- Grade: B+ (controlled measurement)
- Bucket: linux-cpu. The counterpoint measurement: for steady service workloads eevdf default is neutral, and the wins come from the new latency hints — the regression is mix-dependent not universal. Both findings true: the scheduler change costs database-shaped mixes a generation while helping interactive latency. Workload shape determines which kernel scheduler era you want — again no universal answer.
