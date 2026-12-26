# Wave: entry 4641 (2026-12-26)

## 4641. kv cache offloaded inference spends 99 percent of latency on pcie transfers with gpus consuming only 28 percent of rated tdp and workloads exceeding the critical cached-to-prefill ratio by orders of magnitude — measurement — https://arxiv.org/html/2601.19910

- Grade: B+ (controlled measurement)
- Bucket: serving. The offload wall quantified: cpu memory offload converts inference into a pcie-copy problem with gpus idle at quarter power making offload a capacity-of-last-resort not a performance strategy — 99 percent transfer. gpu idle. Capacity trade.
