# Wave: entry 4381 (2026-12-26)

## 4381. page shrinking accounts for 54.8 percent of memory reclaim latency despite involving no io with writeback only 45.2 percent: reclaim is victim-preparation-bound not storage-bound — measurement — https://www.usenix.org/system/files/atc25-li-wentong.pdf

- Grade: A- (peer-reviewed measurement, ATC)
- Bucket: linux-memory. The reclaim latency decomposition documented: victim preparation exceeds io time making reclaim speed kernel-limited not device-limited — preparation dominates. Storage is minor. Reclaim is kernel-bound.
