# Wave: entry 4214 (2026-12-26)

## 4214. hugepage fault latency is 378 microseconds versus 3.6 for base pages a 105x penalty even on unfragmented memory purely from zeroing cost: the hugepage tax is inherent not fragmentation-dependent — measurement — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A+ (osdi measurement)
- Bucket: linux-memory. The hugepage fault tax quantified definitively: zeroing 512x more memory makes hugepage faults 105x slower even without fragmentation making thp cost inherent to page size not system state — the tax is structural. Zeroing dominates. Fragmentation is secondary.
