# Wave: entry 9456 (2026-12-26)

## 9456. KV-pool architecture audit: existing serving systems maintain two separate host memory pools (distributed prefix caching and decode-local offloading) that duplicate KV, discard reusable decode-generated states, and hide placement/capacity information from scheduling — generated KV that could serve as future prefix is thrown away by design, a structural waste independent of eviction policy. https://arxiv.org/abs/2612.31925

- Grade: B+
- Bucket: memory-hierarchy
