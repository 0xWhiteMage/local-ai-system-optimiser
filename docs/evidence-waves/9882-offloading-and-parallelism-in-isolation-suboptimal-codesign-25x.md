# Wave: entry 9882 (2026-12-26)

## 9882. PipeMax commodity-GPU measurement: prior work considers offloading and parallelism in isolation with suboptimal results, but pipeline parallelism naturally incurs low communication overhead and keeps only one batch active per GPU at a time — which enables offloading the KV cache of INACTIVE batches, expanding effective GPU memory capacity while sustaining large-batch execution for up to 2.51x higher throughput than vLLM and 1.38-1.42x over state-of-the-art high-throughput systems on an 8-GPU node. System techniques interact multiplicatively when co-designed and destructively when composed naively: the parallelism choice creates the idleness structure the offload exploits, so neither technique evaluated alone predicts the combination. Commodity servers can substitute for premium interconnect exactly where execution structure is exploited. Composition-aware design beats component-wise optimisation — the whole configuration must be measured, not its parts. https://arxiv.org/abs/2605.02189

- Grade: A-
- Bucket: memory-hierarchy
