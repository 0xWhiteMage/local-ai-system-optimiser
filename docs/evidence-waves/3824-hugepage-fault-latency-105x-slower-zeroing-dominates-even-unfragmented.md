# Wave: entry 3824 (2026-12-26)

## 3824. hugepage faults cost 378 microseconds versus 3.6 for base pages on unfragmented memory — 105x slower — because zeroing 512x larger pages dominates before fragmentation even enters — measurement — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A+ (osdi measurement)
- Bucket: thp. The foundational thp fault-cost quantification: the zeroing cost alone is enormous even in the best case, and synchronous compaction adds more under fragmentation — linux greedily upgrades base-page faults into hugepage allocations making the cost mandatory not optional. The latency hit arrives at allocation time before any benefit. thp evidence remains decisively experimental-negative for latency-critical defaults.
