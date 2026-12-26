# Wave: entry 4992 (2026-12-26)

## 4992. speculative prefetch benefit decreases as storage becomes slower because speculative reads compete with demand reads making prefetch a fast-device optimization — measurement — https://arxiv.org/abs/2610.12971

- Grade: B+ (controlled measurement)
- Bucket: linux-io. The prefetch inversion: slow devices benefit less from prefetching because contention dominates making readahead tuning backwards from intuition — counterintuitive. measured.
