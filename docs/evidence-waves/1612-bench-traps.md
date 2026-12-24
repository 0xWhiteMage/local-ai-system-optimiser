# Wave: entry 1612 (2026-12-24)

## 1612. strix halo measurement traps catalogued: memorymax cgroup inheritance silently caps benchmarks, missing icd silently benches cpu while printing plausible numbers — operator measurement notes — https://github.com/tomasreminek/strix-halo
- Grade: B (single-system measured)
- Bucket: measurement. Two silent measurement corruption modes: systemd cgroup memory limits inherited from the calling session turned 24 tok/s into 5.76 tok/s, and llama-bench without a working ICD benchmarks the CPU while reporting plausible-looking GPU numbers. Benchmark validity requires verifying backend selection and cgroup context — the tooling does not warn in either failure mode.
