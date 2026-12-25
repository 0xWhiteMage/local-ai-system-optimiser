# Wave: entry 1904 (2026-12-25)

## 1904. full cpu isolation requires kernel recompilation for nohz_full and rcu_nocb: debian vanilla and rt kernels both lack the configuration — isolation is a build-time decision — low-latency analysis — https://link.springer.com/article/10.1007/s10922-022-09710-3
- Grade: B+ (controlled measurement, network-function context)
- Bucket: scheduler. Why isolation cannot be a runtime target: the full mechanism requires kernel compile-time options most distributions do not enable — even rt kernels. Partial isolation without nohz still suffers timer interrupts on isolated cores. The gap between documentation advice and deployable reality: most isolation guides describe configurations the reader's kernel cannot express. Reinforces advisory-only posture.
