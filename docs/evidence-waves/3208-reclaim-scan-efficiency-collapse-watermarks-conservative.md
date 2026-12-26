# Wave: entry 3208 (2026-12-26)

## 3208. kernel reclaim expects 39340 pages per round but reclaims far fewer: most scanned pages are recently referenced or locked — and default watermarks sit at 1 permille of memory — measurement — https://www.usenix.org/system/files/atc25-li-wentong.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim inefficiency mechanism quantified: scan work does not translate to reclaimed pages because the lru approximation protects most candidates — direct reclaim latency is mostly wasted examination. Watermarks sized for megabyte-era memory are trivially small against gigabyte-scale modern allocations. The watermark-headroom design validated again: the default band cannot bridge allocation rates orders of magnitude larger.
