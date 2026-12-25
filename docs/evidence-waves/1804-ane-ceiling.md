# Wave: entry 1804 (2026-12-25)

## 1804. m5 neural accelerators do not raise the memory ceiling: decode gains vanish on large models where bandwidth binds, both engines converging to the hardware limit — basert measurement — https://arxiv.org/abs/2607.19438
- Grade: A- (systematic benchmark, 15 configurations)
- Bucket: hardware-reality. Vendor-independent confirmation that decode is bandwidth-bound even against apple's own tensor hardware: compute acceleration cannot help memory-bound phases. The dispatch-overhead fraction matters only where compute is NOT the bottleneck's victim — small models gain 1.5-1.75x, large models gain nothing. Model size determines whether engine overhead matters at all.
