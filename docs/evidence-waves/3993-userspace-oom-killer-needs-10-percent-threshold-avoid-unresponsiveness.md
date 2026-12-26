# Wave: entry 3993 (2026-12-26)

## 3993. userspace oom killers require memory thresholds near 10 percent of total memory to avoid system unresponsiveness because sigkill delivery and resource release lag demand: early intervention has a minimum headroom floor — measurement — https://doi.org/10.1145/3361525.3361534

- Grade: A- (controlled measurement)
- Bucket: oom. The userspace oom floor quantified: killing cannot outpace allocation below a large headroom threshold meaning memory oversubscription beyond roughly 90 percent is structurally unmanageable — the oom problem has no complete software solution. Memory oversubscription has hard limits. Oom hardening confirmed experimental.
