# Wave: entry 5452 (2026-12-26)

## 5452. gb10 stock vllm images default max num seqs below production concurrency causing queueing not batching making the explicit flag worth 22 percent throughput — production measurement — https://dendro-logic.com/engineering/dgx-spark-four-iterations-308-tokens-per-second/

- Grade: B+ (production measurement)
- Bucket: gb10. The concurrency cap trap: default engine settings silently cap batching making explicit configuration required for production load — measured production. engine owned.
