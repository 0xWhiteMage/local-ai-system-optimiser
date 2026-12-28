# Wave: entry 9990 (2026-12-26)

## 9990. Bit-aware scaling framework for memory-bounded dense retrieval jointly modeling embedding dimension, quantization precision, model size, corpus size, and index budget: retrieval loss decomposes into effective representation capacity plus an IRREDUCIBLE low-bit distortion floor — the decomposition predicts when high-dimensional low-precision embeddings outperform low-dimensional high-precision ones, when aggressive quantization saturates, and how optimal configurations shift under out-of-domain evaluation and larger corpora. The deployed constraint is bytes per vector, not dimension alone, so dimension-scaling laws mistune real systems. Quantization and capacity trade against each other along a measurable frontier with a floor that more capacity cannot cross: below the precision floor, added dimensions buy nothing. Quantization-then-serve deployments should be configured by bit-aware frontier analysis, not by dimension scaling inherited from full-precision studies — the optimal operating point moves with domain and corpus scale. https://arxiv.org/abs/2612.05551

- Grade: A
- Bucket: quantization-compression
