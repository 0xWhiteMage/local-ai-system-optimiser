# Wave: entry 1936 (2026-12-25)

## 1936. perf profiling imposes 40 percent execution overhead and reports counter values 3-4x lower than direct pmu access: the measurement tool perturbs and miscounts — sigmod measurement — https://db.cs.cmu.edu/papers/2024/kakaraparthy-sigmodrec2024.pdf
- Grade: A- (controlled measurement)
- Bucket: measurement-methodology. The profiler is part of the experiment: perf's child-process architecture interferes with the measured workload, and its counts differ 3-4x from direct pmu access on identical work. Null benchmarks count nonzero events. Any analysis built on perf counters needs validation of the measurement path itself — the profiling overhead is large enough to change the behavior being measured, a heisenberg problem for microarchitectural tuning claims.
