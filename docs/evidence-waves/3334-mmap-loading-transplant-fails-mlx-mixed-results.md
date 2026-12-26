# Wave: entry 3334 (2026-12-26)

## 3334. transplanting llama.cpp mmap loading into mlx gives mixed results: up to 20x speedup for one large model but worse than standard loading for small models and some large configurations — measurement — https://atomgradient.github.io/OptMLX/paper.pdf

- Grade: B+ (controlled measurement)
- Bucket: apple-silicon. The technique-transfer failure documented: mmap benefits depend on model size and framework memory design — mlx pread loading already suits its architecture. Framework techniques are not portable optimizations: what makes llama.cpp fast is integrated with its memory model. Explains why cargo-culting optimization techniques across frameworks fails.
