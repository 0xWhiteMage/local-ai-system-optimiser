# Wave: entry 3348 (2026-12-26)

## 3348. dense 30b models hit sharp throughput collapse after batch 128 with latency spiking to 93 seconds while moe sustains growth across the whole range: batch ceilings are architecture-determined — measurement — https://dl.acm.org/doi/full/10.1145/3832810.3832894

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The batch-scaling boundary documented: dense models hit the kv-cache memory wall exactly where throughput should peak — the capacity collapse is sharp not gradual. Moe active-parameter sparsity keeps memory traffic low enough to scale. Model architecture determines the achievable operating point before any system tuning.
