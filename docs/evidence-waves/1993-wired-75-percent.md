# Wave: entry 1993 (2026-12-25)

## 1993. mlx server wires 75 percent of ram at startup via set_wired_limit: wired memory cannot be swapped or compressed — the memory pressure is invisible to the os — root cause analysis — https://github.com/ml-explore/mlx-lm/issues/883
- Grade: A- (root-caused production incident)
- Bucket: apple-platform. The mechanism nailed: wired memory is excluded from every os reclamation path, so the os safety signals (memoryPressure) never fire while the system walks into kernel panic. The default configuration wires three quarters of the machine before a single token is served. This is exactly the failure shape macgpu prevents by sizing the wired limit with headroom — vendor-default memory management is structurally unsafe for large-model serving on apple silicon.
