# Wave: entry 1164 (2026-12-24)

## 1164. userspace idle instructions umwait/mwaitx wake latencies measured across x86 microarchitectures — ACM analysis — https://doi.org/10.1145/3676151.3719370
- Grade: A (peer-reviewed cross-architecture measurement)
- Bucket: idle-latency. User-space idle-state instructions show architecture-dependent wake latencies, with Gracemont differing ~70% from PAUSE-based waiting — spin-waiting versus sleeping is a measurable latency/power trade-off at the microsecond level, relevant to serving-thread synchronization design but not OS-tunable.
