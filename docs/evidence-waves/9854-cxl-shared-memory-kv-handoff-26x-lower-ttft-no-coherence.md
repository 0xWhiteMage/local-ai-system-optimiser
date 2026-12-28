# Wave: entry 9854 (2026-12-26)

## 9854. TraCT rack-scale measurement: disaggregated LLM serving pays KV-transfer cost through the network stack, while CXL shared memory can eliminate the transfer entirely — but current CXL devices lack cross-host atomics and cache coherence, requiring two-tiered locks and software-managed visibility protocols over non-coherent memory. The result: 2.6x lower average TTFT, 3.0x lower P99 TTFT, 1.9x higher goodput than LMCache at 100 concurrent sessions. The network-transfer bottleneck in disaggregated serving is an artifact of interconnect choice, not an architectural necessity — shared-memory fabrics subsume both handoff and prefix reuse into the same substrate. But the coherence gap means correctness is now software-managed: the performance is real only if the visibility protocol is right, shifting the verification burden from the network layer to the memory layer. New-memory-system benefits arrive with new correctness obligations attached. https://arxiv.org/abs/2612.13607

- Grade: A-
- Bucket: memory-hierarchy
