# Wave: entry 2227 (2026-12-25)

## 2227. kv cache compression is surprisingly harmful for latency: increases latency across all weight quantization methods — weight-only methods pushed back toward fp16 levels — systematic measurement — https://arxiv.org/pdf/2508.16712v1
- Grade: A- (systematic measurement)
- Bucket: quantization. A significant negative replication: kv quantization's compute overhead exceeds its bandwidth saving across configurations — the decompression math costs more than the bytes saved buy. Quantization latency benefits are not additive; each compression step must justify itself independently. Also confirms quantization does not always reduce latency in online serving — offline batch gains don't transfer. The kv-quant-is-free assumption measured wrong again.
