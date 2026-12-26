# Wave: entry 5883 (2026-12-26)

## 5883. the original llama cpp mmap adoption was motivated by 100x faster loading through page cache reuse making the gb10 evidence of mmap being 6x slower a complete platform inversion of the design rationale and demonstrating platform dependent optimization — historical upstream documentation — https://github.com/ggml-org/llama.cpp/pull/613

- Grade: A- (historical upstream documentation)
- Bucket: measurement-evidence. Mmap rationale inverted by platform: designed for 100x speedup on cache friendly systems but 6x slower on gb10 unified memory making the original optimization a pessimization by platform — no universal configuration principle exemplified.
