# Wave: entry 2331 (2026-12-25)

## 2331. nvfp4 prefill throughput 20677 tok/s on rtx 5090 versus 5658 for awq: format determines prefill speed massively on blackwell — measured — https://sharvenrane.com/blog/local-llm-engines-rtx-5070-ti
- Grade: B+ (controlled measurement)
- Bucket: quantization. Nvfp4's speed advantage quantified at consumer level: nearly 4x prefill versus int4-weight-only on blackwell hardware. The format-speed coupling is hardware-generation-dependent (blackwell native fp4 support). Quantization choice is a hardware-generation decision as much as a quality decision — matches the kernels-not-format earlier finding with the other side of the coin.
