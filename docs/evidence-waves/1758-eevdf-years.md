# Wave: entry 1758 (2026-12-25)

## 1758. eevdf database regression persists years after introduction: 6.12-6.15 all 5-10 percent lower throughput and 8-12 percent higher latency than 6.5, worse in sched_batch mode — aws controlled reproducer measurements — https://github.com/aws/repro-collection/blob/main/repros/repro-mysql-EEVDF-regression/results/20250428/README.md
- Grade: A- (controlled multi-kernel reproducer, aws-published)
- Bucket: scheduler. Kernel scheduler regressions persist for years and compound: EEVDF's database penalty measured across four kernel generations with no improvement. Production-grade reproducer methodology (separate loadgen host, realistic thread counts) — synthetic tests that missed it are named as the reason it survived. Corroborates the kernel-regressions-live-years finding with the strongest controlled evidence yet, and validates the project's no-scheduler-automation stance.
