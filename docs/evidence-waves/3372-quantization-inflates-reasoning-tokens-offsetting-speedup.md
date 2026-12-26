# Wave: entry 3372 (2026-12-26)

## 3372. int4 and int3 quantization preserve accuracy but increase reasoning token usage: quantized models generate longer chains of thought even when correct — the per-token speedup is offset — measurement — https://aclanthology.org/2026.emnlp-main.2059.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: quantization. The hidden quantization cost discovered: accuracy-only evaluation misses that compressed models ramble — more intermediate steps more semantic repetition. End-to-end serving cost rises even as per-token cost falls. Quantization evaluation must measure total tokens not just accuracy and speed: the compression tax appears in generation length.
