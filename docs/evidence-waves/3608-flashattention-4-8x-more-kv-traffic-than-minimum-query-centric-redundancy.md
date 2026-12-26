# Wave: entry 3608 (2026-12-26)

## 3608. flashattention incurs 4.3-8.7x more kv cache traffic than the theoretical minimum because one-query-per-cta packing reloads shared prefixes: decode attention memory traffic is multiply redundant — measurement — https://arxiv.org/abs/2511.22333

- Grade: A- (peer-reviewed measurement)
- Bucket: inference-physics. The attention-kernel memory waste quantified: redundant kv loading means even memory-bound decode does not achieve the bandwidth bound it theoretically could — implementation inefficiency is 4-8x of the necessary traffic. Decode optimization headroom exists inside kernels not just around them. Memory-bound does not mean memory-optimal.
