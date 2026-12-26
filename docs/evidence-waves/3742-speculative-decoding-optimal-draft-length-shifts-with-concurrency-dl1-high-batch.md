# Wave: entry 3742 (2026-12-26)

## 3742. optimal speculative decoding draft length shifts with concurrency: long drafts win at low batch but draft length 1 wins at high batch when verification costs dominate — measurement — https://arxiv.org/html/2604.09557v2

- Grade: B+ (controlled measurement)
- Bucket: serving. The speculation-concurrency interaction documented: draft length is a load-dependent variable not a fixed configuration because verification cost scales with batch while acceptance gain does not — speculative decoding self-neutralizes at high utilization. Draft models 10-20x smaller with 3-5 tokens optimal only in memory-bound regimes. Speculation is operating-point-specific.
