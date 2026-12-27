# Wave: entry 9479 (2026-12-26)

## 9479. LLM serving simulation validity measurement: the four dominant dynamic mechanisms — MoE routing, cross-request prefix KV reuse, dynamic sparse-attention page selection, and speculative decoding acceptance — are coupled and input/state dependent; simulators that omit them via static uniform abstractions or model them as decoupled per-token histograms produce severe inaccuracies in load balance, memory bandwidth, and tail latency that distort architectural decisions, meaning serving-systems conclusions from static simulation do not transfer to real dynamic workloads. https://arxiv.org/abs/2612.38243

- Grade: A-
- Bucket: measurement-validity
