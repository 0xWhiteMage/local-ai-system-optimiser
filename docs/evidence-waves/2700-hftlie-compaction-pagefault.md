# Wave: entry 2700 (2026-12-26)

## 2700. low latency trading shop traces multi-millisecond pauses to direct compaction inside page faults: glibc malloc hugetlb marks the heap, default defrag makes faults wait, uptime-matched fragmentation growth — operational forensics — https://hftlie.com/ch31/

- Grade: B+ (operational forensics, mechanism-complete)
- Bucket: linux-memory. The full failure chain documented end-to-end in a latency-critical shop: library setting (glibc.malloc.hugetlb=1) marks heap memory, default defrag=madvise makes faults in marked memory stall for compaction, fresh boots have plentiful 2MB blocks so benchmarks pass, weeks of uptime fragment memory and pauses appear at random on random hosts — the exact irreproducible-in-testing shape. The interaction is subtle: in madvise mode glibc marks memory, in always mode it does nothing — so the same library tunable is harmless or harmful depending on the host THP mode. Mechanism-complete evidence that THP harm is a system-state function, keeping thp correctly experimental.
