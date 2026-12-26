# Wave: entry 2754 (2026-12-26)

## 2754. bounded reclaim actuator controlled ablation: psi-guided zram plus one-time 96mib cgroup reclaim reduces compute p99 6 percent while sqlite result statistically indistinguishable — same knob different outcome per workload — controlled measurement — https://arxiv.org/abs/2608.13689

- Grade: A- (controlled ablation, proper statistics)
- Bucket: linux-memory. The reclaim-value-of-nothing evidence: a carefully controlled 180-case ablation found the same memory intervention helps one workload and does nothing measurable for another on the same host — the intervention is not wrong, it is workload-shaped. Six percent p99 for compute, statistical noise for sqlite. This is the operating-point finding at its purest: even a correct mechanism with correct tuning produces workload-dependent outcomes. The qualification harness itself (root access, kernel config, writable reclaim interface checked per vm) is model measurement infrastructure.
