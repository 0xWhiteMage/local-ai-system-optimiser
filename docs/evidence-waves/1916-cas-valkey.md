# Wave: entry 1916 (2026-12-25)

## 1916. cache aware scheduling lowers valkey p99 latency 25 percent on epyc: kernel 7.2+ feature groups threads onto shared llc — kernel version itself delivers tunable-class wins — kernel development measurement — https://www.phoronix.com/news/Linux-7.5-Scheduler-Win
- Grade: B+ (kernel developer measurement on epyc)
- Bucket: scheduler. The kernel catching up to what manual pinning approximates: cache-aware scheduling automates part of the locality benefit pinning provides, without the capacity cost. Reinforces the kernel-version theme: scheduler improvements arriving upstream are worth more than userspace tuning of older kernels — the best scheduler tuning is often a newer kernel.
