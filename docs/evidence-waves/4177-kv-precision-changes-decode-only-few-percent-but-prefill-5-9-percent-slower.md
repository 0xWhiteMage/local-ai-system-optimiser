# Wave: entry 4177 (2026-12-26)

## 4177. kv cache precision nvfp4 fp8 bf16 changes decode throughput only a few percent but nvfp4 prefill is 5-9 percent slower: cache quantization cost is phase-asymmetric — measurement — https://arxiv.org/abs/2612.17856

- Grade: A- (controlled measurement)
- Bucket: serving. The kv precision phase asymmetry quantified: decode barely notices precision while prefill pays measurably making cache quantization a phase-dependent tradeoff — kv compression cost depends on phase. Decode tolerant prefill sensitive. Precision cost is asymmetric.
