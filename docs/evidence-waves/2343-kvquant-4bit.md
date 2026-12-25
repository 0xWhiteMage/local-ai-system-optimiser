# Wave: entry 2343 (2026-12-25)

## 2343. 4-bit kv quantization achievable with under 0.02 perplexity delta with proper outlier handling: kvquant non-uniform per-channel — neurips — https://proceedings.nips.cc/paper_files/paper/2024/file/028fcbcf85435d39a40c4d61b42c99a4-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: quantization. The positive kv-quantization result properly conditioned: careful quantization can be nearly free — but the method details determine everything. Combined with the harmful-latency and error-accumulation evidence: kv quantization is neither free nor harmful universally — it's implementation-quality-dependent. Users measuring their own workloads is the only resolution, exactly the experimental-pipeline philosophy.
