# Wave: entry 5524 (2026-12-26)

## 5524. decode attention is latency bound rather than dram bound at low batch with short kv lengths making the memory bound verdict conditional on sufficient parallelism — vendor documentation — https://docs.nvidia.com/cutlass/latest/media/docs/cpp/efficient_blackwell_attention_decode.html

- Grade: A (vendor documentation)
- Bucket: serving-evidence. IMPORTANT NUANCE the decode bottleneck taxonomy: small batch short context decode is latency bound not bandwidth bound making bandwidth optimization useless there — vendor documented. refines memory bound verdict with shape dependence.
