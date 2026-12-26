# Wave: entry 2762 (2026-12-26)

## 2762. oracle documentation of extfrag index interpretation: negative means allocation succeeds without compaction, near zero means shortage not fragmentation, near one means compaction should help — compared against vm extfrag_threshold — vendor documentation — https://blogs.oracle.com/linux/linux-memory-compaction-part-2

- Grade: A- (vendor kernel documentation)
- Bucket: linux-memory. The fragmentation diagnostic semantics documented: the extfrag index distinguishes allocation failure caused by fragmentation (compaction helps) from memory shortage (only reclaim helps) — the two failures need opposite responses, and the kernel already computes which one you have. Supports the compaction-stall detection's framing: stalls with high failure counts mean fragmentation is winning, but the remediation differs by which failure type dominates.
