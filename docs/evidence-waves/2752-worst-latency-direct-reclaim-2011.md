# Wave: entry 2752 (2026-12-26)

## 2752. direct reclaim worst-case allocation latency measured at 223 usec versus 50-75 tuned: even in 2011 the tunable watermark motivation was worst-case latency not average — kernel list documentation — https://lists.openwall.net/linux-kernel/2011/02/10/381

- Grade: C+ (kernel-community measurement documentation)
- Bucket: linux-memory. The antiquity of the watermark evidence: worst-case allocation latency tripling under direct reclaim was measured and motivated the tunable fifteen years ago — the mechanism is not new, only newly relevant at inference memory scales. Tail-latency sensitivity to reclaim is a permanent property of the kernel's design, not a regression to be fixed — hence headroom rather than elimination as the correct posture.
