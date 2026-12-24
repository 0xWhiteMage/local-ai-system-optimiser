# Wave: entry 1310 (2026-12-24)

## 1310. malloc never returns null on linux or macos: only windows reports allocation failure; elsewhere the oom killer picks victims — reliability as illusion — https://arxiv.org/abs/2208.08484
- Grade: A- (controlled cross-OS behavioral measurement)
- Bucket: memory-overcommit. The overcommit reality measured across six operating systems: malloc returns NULL on OOM only on Windows — Linux, macOS, Android, iOS and FreeBSD all kill processes instead, and not necessarily the offender. Applications cannot reliably detect memory exhaustion at allocation time: failure appears later at page-touch time as a kill. Inference capacity planning cannot rely on allocation-failure signals — validating the project's MemAvailable watchdog design.
