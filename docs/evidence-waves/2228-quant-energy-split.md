# Wave: entry 2228 (2026-12-25)

## 2228. quantization energy benefits are format-specific: up to 30 percent improvement but 8-bit activation saves minimal energy while some configurations cost more than fp16 despite latency gains — systematic measurement — https://arxiv.org/pdf/2508.16712v1
- Grade: A- (systematic measurement)
- Bucket: quantization. The latency-energy split in quantization: faster doesn't mean lower energy — dequantization compute burns power even as it saves time. 4-bit delivers real savings, 8-bit activation largely doesn't. Quantization selection is a three-way objective (latency, energy, quality) with no configuration winning all three — yet another dimension where the optimum depends on which objective binds.
