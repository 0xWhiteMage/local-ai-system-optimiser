# Wave: entry 1753 (2026-12-24)

## 1753. zram on an ai machine measured holding 35.8 gb of real ram to save 5: quantised model pages compress only 1.14 to 1, and the evicted pages were exactly the cache keeping the model fast — the three thieves measurement — https://freedzhost.cloud/ram-zram-swap.html
- Grade: B+ (operator measurement with mechanism)
- Bucket: memory-management. The zram-on-inference-data finding reaches production: quantized model weights are pre-compressed data, so zram's compression ratio collapses from the desktop 3:1 to 1.14:1 — meaning zram can occupy MORE memory than it saves while evicting the file cache that performance depends on. Double corruption: cost without benefit. Distros defaulting zram to full RAM size are silently pessimizing inference machines.
