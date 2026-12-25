# Wave: entry 2414 (2026-12-25)

## 2414. upstream kernel adds per-core epp boost because default droops for bursty mostly-busy workloads: global performance epp burns power, min perf pins cores — no good existing answer — kernel patch documentation — https://patchew.org/linux/20260728073150.54964-1-void@manifault.com/
- Grade: A- (upstream kernel patch documentation)
- Bucket: cpu-frequency. The kernel itself acknowledges the governor gap: no existing configuration serves bursty latency-sensitive workloads without cost. The documented tradeoff — global performance epp costs power everywhere; min perf pins cores even during idle — is exactly the optimization landscape cpugov navigates. Upstream confirms the problem is real and unsolved by defaults, validating the experimental tier rather than promotion: even the kernel doesn't know the universal answer.
