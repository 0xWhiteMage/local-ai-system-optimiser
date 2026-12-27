# Wave: entry 6367 (2026-12-26)

## 6367. user reports find kernel 7.0.0-1025 causing memory corruption and system freezes with sigsegv and sigbus bursts in unrelated userspace processes while memtester passes making the kernel update itself a corruption source invisible to memory testing — operational report — https://forums.developer.nvidia.com/tag/dgx-spark-issue/1214

- Grade: C+ (multiple operational reports)
- Bucket: linux-evidence. Update hazard evidence: kernel updates can introduce memory corruption invisible to standard memory tests so post update validation must include workload stability testing not just memory diagnostics — update evidence.
