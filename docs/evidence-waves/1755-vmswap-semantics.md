# Wave: entry 1755 (2026-12-24)

## 1755. vmswap counts only anonymous pages and excludes swapped shared memory — 66 gib per hour moving through zram while the model's shared memory budget stayed resident — detailed sampler analysis — https://tsvinc.dev/posts/strata-engine-in-zram-swap-off/
- Grade: B+ (careful instrumentation analysis)
- Bucket: measurement-methodology. Swap accounting is subtle: VmSwap undercounts because shared memory swap is invisible per-process — the model's residency can only be verified host-wide. 66GiB/hour moving through zram compression-decompression is real cpu cost invisible in throughput numbers. Careful operators now read accounting semantics before drawing conclusions — the measurement-methodology discipline spreading through the community.
