# Wave: entry 4558 (2026-12-26)

## 4558. kv cache compression has a free zone at 2-3x ratio that is essentially lossless on both gqa and mha architectures beyond which degradation patterns diverge sharply — measurement — https://arxiv.org/abs/2607.12550

- Grade: B+ (controlled measurement, cross-architecture)
- Bucket: serving. The compression free zone exact: 2-3x kv compression is free making moderate compression universally safe while aggressive compression is architecture-dependent — 2-3x is free. Beyond splits. Architecture matters.
