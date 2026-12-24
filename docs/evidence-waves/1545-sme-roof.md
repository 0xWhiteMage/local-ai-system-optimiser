# Wave: entry 1545 (2026-12-24)

## 1545. accelerated matrix units cannot help memory-bound operators: sme doesn't raise the memory roof so decode operators gain nothing from the extra compute — multi-ceiling roofline analysis — https://arxiv.org/abs/2606.16332
- Grade: A- (systematic modeling validated on hardware)
- Bucket: roofline. The multi-ceiling insight: specialized compute units (SME, tensor units) add compute ceilings but share the SAME memory bandwidth roof — memory-bound operators are memory-bound on every backend. Decode-time inference operators sit below even the CPU ridge: moving them to accelerated units gains nothing. Hardware acceleration is compute-ceiling-only; decode's constraint is the shared roof.
