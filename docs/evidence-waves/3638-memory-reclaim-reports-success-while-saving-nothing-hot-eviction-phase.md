# Wave: entry 3638 (2026-12-26)

## 3638. once cold pages are exhausted the kernel keeps satisfying reclaim requests by evicting hot pages that immediately fault back: memory dot reclaim reports success for steps that saved nothing — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The reclaim-success dishonesty documented: the interface reports pages reclaimed not memory saved — evicting hot pages satisfies the counter while every page returns within the settle window. Interval slowdown reaches 2.7x for zero benefit. Reclaim effectiveness requires measuring refault not just eviction.
