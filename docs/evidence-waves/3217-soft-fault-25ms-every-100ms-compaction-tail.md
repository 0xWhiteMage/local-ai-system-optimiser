# Wave: entry 3217 (2026-12-26)

## 3217. some workloads suffer a 25 millisecond soft page fault every 100 milliseconds from compaction and reclamation during hugepage allocation: tail latency dominates service behavior — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The periodic hugepage stall documented: memory management generates rhythmic 25ms freezes — a quarter of all time in fault handling for affected workloads. Latency-critical inference inherits these stalls if hugepages are enabled: the cost is periodic, severe, and invisible in averages. Another quantified instance of the thp tail-concentration mechanism.
