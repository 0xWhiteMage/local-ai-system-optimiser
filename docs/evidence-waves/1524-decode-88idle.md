# Wave: entry 1524 (2026-12-24)

## 1524. decode tensor cores sit 88 percent idle: every decode kernel clusters deep in the memory-bound roofline region across all attention architectures — h200 phase-aware measurement — https://arxiv.org/html/2605.11999v1
- Grade: A (systematic measurement, 10-20 repetitions per cell)
- Bucket: decode-mechanics. Why power caps can't bind on decode, measured directly: every decode kernel across all attention architectures sits orders of magnitude below the roofline ridge — tensor cores over 88% idle, SM clock irrelevant. The decode-phase power-cap inertness finding replicated with architectural thoroughness: it's not one model or setup, it's the arithmetic structure of decode itself.
