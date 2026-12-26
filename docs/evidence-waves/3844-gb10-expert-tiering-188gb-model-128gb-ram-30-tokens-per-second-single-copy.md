# Wave: entry 3844 (2026-12-26)

## 3844. a 188gb moe model decodes at 30 tokens per second on a 128gb dgx spark through single-copy expert tiering with ssd reads overlapping gpu compute: unified memory enables class-breaking capacity — measurement — https://arxiv.org/abs/2612.15161

- Grade: A- (target hardware measurement)
- Bucket: gb10-unified. Directly target-hardware evidence: cpu-gpu shared dram bandwidth means expert caching is zero-sum and single-copy placement matters — the tier beats cpu-compute 3.4x and naive streaming 2.6x. Unified memory capacity oversubscription is viable with the right memory discipline. Validates the unified-memory tier design as load-bearing.
