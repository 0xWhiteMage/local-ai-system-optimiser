# Wave: entry 2975 (2026-12-26)

## 2975. apple silicon decode achieves about 85 percent of theoretical peak bandwidth with output head reads reaching 471 gb/s on m2 max: quantization format changes bandwidth utilization patterns nonlinearly — profiling measurement — https://arxiv.org/html/2508.08531

- Grade: B+ (profiling measurement)
- Bucket: apple-silicon. The achievable-bandwidth ceiling on apple hardware quantified: 85 percent of spec is the realistic decode envelope — capacity arithmetic should use achieved bandwidth not spec. Quantization formats interact with hardware paths: fp16 deviates from bit-width ordering thanks to direct hardware support — memory traffic is implementation-shaped not just size-shaped.
