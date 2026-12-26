# Wave: entry 3968 (2026-12-26)

## 3968. memory reclaim value is layout-determined: packed hot objects save 50 percent memory at 1 percent hot fraction while scattered layouts save 0 percent once hot fraction reaches 20 percent — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The hotness-fragmentation mechanism quantified: when hot and cold objects share pages the page cannot be reclaimed making application memory layout the determinant of reclaim economics — compression savings evaporate with object scattering. Memory savings are a data-layout property. Reclaim effectiveness is application-shaped.
