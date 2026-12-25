# Wave: entry 1929 (2026-12-25)

## 1929. watermark_scale_factor exists because facebook measured thundering herds in direct reclaim on 140gb machines: allocation bursts routinely exceeded default watermarks — the kernel commit itself — torvalds/linux 795ae7a — https://github.com/torvalds/linux/commit/795ae7a0de6b834a0cc202aa55c190ef81496665
- Grade: A+ (kernel commit documentation, production-motivated)
- Bucket: memory-management. Vendor-grade evidence for the memory watermark target design: the tunable exists precisely because large-memory machines need proportionally larger watermark steps than the defaults provide — bursts exceed the default 0.1% steps and force direct reclaim thundering herds. The kernel's own solution is the same mechanism the target applies with larger values. The target's design is the kernel documentation's intent, applied at the scale gpu allocation bursts actually need.
