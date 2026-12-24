# Wave: entry 1420 (2026-12-24)

## 1420. apple silicon mmu efficiency degrades with working-set size: fp16 shows 13 percent tlb miss rate versus better locality at quantized precisions — profiling measurement — https://arxiv.org/html/2508.08531
- Grade: A- (microarchitectural profiling)
- Bucket: apple-memory. Quantization's hidden benefit on Apple Silicon: lower-precision models have better memory locality — FP16 shows the worst spatial locality (13% TLB misses, 6% MMU utilization) while quantized variants reduce misses substantially. Memory-management-unit efficiency is working-set-size-dependent: smaller footprints don't just fit better, they translate better.
