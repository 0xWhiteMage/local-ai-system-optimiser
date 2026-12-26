# Wave: entry 4879 (2026-12-26)

## 4879. splitting writeback across multiple volumes lifts tpc-c throughput from 444k to 544k nopm and halves max transaction latency from 1238 to 502 ms making writeback parallelism first-order — measurement — https://arxiv.org/abs/2609.12597

- Grade: B+ (controlled measurement)
- Bucket: linux-io. The writeback parallelism win: multi-volume drain spreads the single-flusher bottleneck yielding 22 percent throughput and 2.5x latency improvement — parallel flush wins. structural fix.
