# Wave: entry 2201 (2026-12-25)

## 2201. apple silicon achieves 85 percent of theoretical peak memory bandwidth in inference decode: lm head reads reach 471 gb/s — utilization varies by quantization format — profiling measurement — https://arxiv.org/html/2508.08531
- Grade: A- (profiling measurement)
- Bucket: apple-platform. The apple bandwidth-utilization figure measured: much higher than the 27-40 percent x86-cpu figures — the unified memory architecture and accelerator-friendly access patterns show in utilization. Contextualizes apple inference: the platform is genuinely efficient at the memory-bound decode task, not just capacious. Per-component bandwidth ordering depends on quantization format — another layer of the no-universal picture.
