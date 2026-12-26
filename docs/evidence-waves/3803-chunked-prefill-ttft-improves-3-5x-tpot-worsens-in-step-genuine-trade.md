# Wave: entry 3803 (2026-12-26)

## 3803. enabling chunked prefill improves ttft 3.5x at p95 while tpot worsens in step from 112 to 125ms: the latency trade is real not free — measurement — https://arxiv.org/abs/2611.05991

- Grade: B+ (controlled measurement)
- Bucket: serving. The chunked-prefill tradeoff quantified: smaller chunks cost up to 25 percent prefill overhead while larger chunks amortize to near-negligible — chunk size selection balances decode smoothness against prefill efficiency. No chunk size is universally correct because it trades one latency metric for another. Engine configuration is workload-slo-shaped.
