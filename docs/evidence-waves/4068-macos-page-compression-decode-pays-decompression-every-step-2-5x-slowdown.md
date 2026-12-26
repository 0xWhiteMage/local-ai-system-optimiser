# Wave: entry 4068 (2026-12-26)

## 4068. macos page compression of active kv cache forces decompression before every attention step and recompression after: concurrent execution slows 2.5x on memory-constrained apple silicon — measurement — https://arxiv.org/abs/2609.19169

- Grade: A- (controlled measurement on apple silicon)
- Bucket: macos. The compression decode tax quantified on apple silicon: once memory pressure triggers compression of active inference memory every token pays the decompression cost making memory headroom the binding constraint on concurrent serving — compressed active memory is per-step tax. Macos memory pressure directly taxes decode. Headroom is throughput on unified memory.
