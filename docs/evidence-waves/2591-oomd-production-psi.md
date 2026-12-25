# Wave: entry 2591 (2026-12-25)

## 2591. facebook oomd production memory management uses psi triggers: protected cgroup with memorymin, systemd integration, pressure threshold driven kills before kernel oom — vendor production documentation — https://github.com/facebookincubator/oomd/blob/main/docs/production_setup.md
- Grade: A- (vendor production documentation)
- Bucket: memory-management. Production grade memory pressure response documented: proactive pressure triggered killing beats reactive oom — the kernel oom killer fires too late. Meta operates this at fleet scale. Validates pressure-aware memory monitoring as the operationally correct posture, and the memorymin protection pattern for critical services.
