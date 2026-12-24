# Wave: entry 1124 (2026-12-24)

## 1124. irq impact on gpu inference measured at 0.0276 percent of runtime — eunomia ebpf measurement — https://eunomia.dev/blog/2026/05/24/measuring-cpu-noise-in-gpu-inference-with-ebpf/
- Grade: B+ (eBPF-instrumented measurement, type distribution breakdown)
- Bucket: irq-myth. Instrumented measurement of GPU inference: 653 soft IRQs over 4.99s totalling 1.38ms — 0.0276% of runtime, dominated by TIMER and RCU housekeeping — IRQ affinity tuning for single-node inference optimises a rounding error. Measured refutation of popular tuning-guide advice.
