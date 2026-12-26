# Wave: entry 3701 (2026-12-26)

## 3701. memory savings from compression collapse to zero when objects are scattered because every page holds at least one hot object: object placement determines reclaim effectiveness more than compression algorithm — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The placement-savings dependence quantified: packed layouts save 55-70 percent while scattered layouts save 0-37 percent under identical compressors — hotness fragmentation defeats the mechanism entirely. Reclaim effectiveness is an application-memory-layout property not a kernel-tunable. Explains why compression benefits vary wildly across workloads.
