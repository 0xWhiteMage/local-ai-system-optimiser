# Wave: entry 2589 (2026-12-25)

## 2589. simd aware weight packing required for quantized gemv efficiency: strided layout avoids reduction operations — weight format and memory layout determine mac utilization — arm analysis — https://arxiv.org/abs/2501.00032
- Grade: A- (analysis with measurement)
- Bucket: inference-architecture. The weight layout mechanism: quantized weight packing must match simd lane structure or reduction overhead consumes the gains. Memory layout is a compute performance variable on bandwidth bound hardware — counterintuitive but measured. Decode speed depends on byte arrangement not just byte count.
