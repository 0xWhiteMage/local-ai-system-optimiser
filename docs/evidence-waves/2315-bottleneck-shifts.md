# Wave: entry 2315 (2026-12-25)

## 2315. bottleneck operator shifts between ffn and attention with scale and context: attention dominates beyond 16-32k, ffn at typical lengths — systematic characterization — https://arxiv.org/abs/2512.01644
- Grade: A- (systematic characterization)
- Bucket: inference-architecture. The optimization-target migration mapped: at typical contexts decode bottlenecks differ by model scale; attention dominates universally in long context. Kernel-level optimizations must match the operating point — attention optimization matters increasingly as context grows. Explains why measured kernel improvements don't transfer across context lengths.
