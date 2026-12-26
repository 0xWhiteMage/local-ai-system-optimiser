# Wave: entry 3489 (2026-12-26)

## 3489. a hugepage allocation can cost hundreds of microseconds through fallback compaction paths: at typical tlb miss cost a hugepage must avert over 33 thousand tlb misses to pay for itself — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The hugepage break-even arithmetic quantified: the allocation-side cost is large enough that only long-lived hot memory recovers it — short-lived or cold allocations are pure loss. Explains why thp benefits concentrate in stable working sets and reverse in churning ones. The promotion decision is an economic calculation the kernel makes blindly.
