# Wave: entry 3373 (2026-12-26)

## 3373. thp tuning yields higher single-threaded throughput but performance degrades when the application uses all cpus and competes with khugepaged: the scanner itself becomes contention — measurement — https://usenix.org/system/files/atc20-zhu-weixi_0.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The khugepaged competition effect documented: background promotion consumes cpu that loaded systems cannot spare — the optimization eats what it optimizes. Explains inconsistent thp reports: single-threaded tests show gains, fully-loaded production shows losses. Saturated systems should not run memory-scanning daemons.
