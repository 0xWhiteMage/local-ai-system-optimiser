# Wave: entry 2064 (2026-12-25)

## 2064. h100 uncorrectable memory errors 3.2x more frequent per gpu than a100: memory density trades resilience for capacity — node mtbe 154-292 hours means multi-gpu nodes error every one to two weeks — 11.7 million gpu-hours — https://dl.acm.org/doi/full/10.1145/3712285.3759821
- Grade: A (massive production telemetry, peer-reviewed)
- Bucket: reliability. The reliability scaling law quantified: newer denser memory is less reliable per device, and at node scale errors are weekly events not rare exceptions. Prior error history predicts future errors. For inference operators: gpu memory errors are a when-not-if operational reality — capacity planning must include failure handling, and single-gpu workstations inherit the same physics at longer timescales.
