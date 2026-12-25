# Wave: entry 2617 (2026-12-25)

## 2617. prefetcher benefit limited by bandwidth ceiling in multithreaded execution: single threaded scan gains 75 percent response time but parallel execution gains little — vldb measurement — http://www.vldb.org/pvldb/vol13/p840-sirin.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: hardware. The prefetcher value inversion with parallelism: prefetching helps exactly when bandwidth is idle and stops helping when threads saturate it. Decode inference is already bandwidth saturated — prefetchers cannot help and their wasted bandwidth may hurt. Validates that hardware prefetch tuning is irrelevant or negative for the decode workload shape.
