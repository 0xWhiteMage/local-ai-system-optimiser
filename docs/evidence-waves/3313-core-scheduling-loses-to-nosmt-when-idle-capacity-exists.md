# Wave: entry 3313 (2026-12-26)

## 3313. nosmt outperforms core scheduling whenever idle capacity exceeds about 4 percent in mixed workloads: the security mechanism only pays when the machine is truly saturated — measurement — https://lpc.events/event/4/contributions/285/attachments/252/466/Core_Scheduling.pdf

- Grade: B (conference measurement)
- Bucket: linux-scheduler. The security-performance crossover measured: core scheduling synchronizes siblings at real overhead — when cores are plentiful disabling smt entirely is both simpler and faster. Security mitigation costs are utilization-dependent: the right choice changes with load level. Another no-universal-answer replication at the scheduler layer.
