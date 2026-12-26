# Wave: entry 3179 (2026-12-26)

## 3179. 4-bit kv cache on hopper reaches only 10-19 percent of memory bandwidth making it slower than fp8: quantization without hardware support backfires through dequantization cost — measurement — http://arxiv.org/abs/2611.30027v1

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The quantization-hardware coupling quantified: sub-byte kv compression only pays where the hardware has native support — otherwise dequantization arithmetic costs more than the saved bandwidth buys. Replicates the kv-quantization-inversion finding with the mechanism nailed: the kernel achieves a fraction of bandwidth because compute is the bottleneck. Bit-width reduction is hardware-dependent, not universally beneficial.
