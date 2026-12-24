# Wave: entry 1468 (2026-12-24)

## 1468. no static ksm configuration is optimal: required parameters differ per workload and need adaptive adjustment as memory sharing opportunities change — empirical ksm analysis — https://doi.org/10.1109/hipc.2013.6799096
- Grade: A- (systematic empirical configuration-space study)
- Bucket: ksm. KSM tuning is workload-dependent all the way down: maximum savings require different scan rates and page targets per workload, and optimal settings shift as memory usage patterns change — static configuration leaves savings or imposes costs. Memory deduplication is a control problem not a setting, reinforcing why the project detects-and-warns rather than auto-tunes.
