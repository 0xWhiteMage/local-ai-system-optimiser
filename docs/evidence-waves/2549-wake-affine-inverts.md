# Wave: entry 2549 (2026-12-25)

## 2549. wake affine scheduler heuristic inverts with system load: disabling improves 10-15 percent lightly loaded but costs 17 percent heavily loaded — interrupt driven pulling — kernel developer measurement — https://lpc.events/event/11/contributions/1044/
- Grade: A- (kernel-developer measurement)
- Bucket: cpu-scheduling. The wake-placement heuristic inversion measured on database workloads: the same scheduler feature helps or hurts depending on load level, and interrupt heavy workloads confuse the relatedness heuristic entirely. Direct replication of the scheduler-configuration workload-dependence evidence with kernel-developer measurement. No correct static answer exists — the heuristic itself is load-sensitive.
