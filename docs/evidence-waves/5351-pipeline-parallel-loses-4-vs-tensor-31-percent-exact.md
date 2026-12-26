# Wave: entry 5351 (2026-12-26)

## 5351. pipeline parallelism loses only 4 percent generation throughput versus 31 percent for tensor parallelism because fewer synchronization points making pp preferable for generation — controlled measurement — https://github.com/ml-explore/mlx/discussions/3300

- Grade: A- (controlled measurement)
- Bucket: serving-evidence. The parallelism comparison exact: pipeline beats tensor for decode heavy serving on memory bandwidth constrained hardware — measured replicated.
