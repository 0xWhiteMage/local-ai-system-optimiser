# Wave: entry 2013 (2026-12-25)

## 2013. memory fragmentation degrades redis 19 percent even with thp functioning: page faults up 2.5x at 80 percent fragmentation — fragmentation is the independent variable — controlled measurement — https://oslab.kaist.ac.kr/wp-content/uploads/esos_files/publication/conferences/international/3297280.3297425.pdf
- Grade: A- (controlled fragmentation measurement)
- Bucket: memory-fragmentation. Clean isolation of fragmentation as the causal variable: same application, same configuration, only the fragmentation state differs — 19% execution time cost and hugepage utilization collapses to 11%. The fragmentation problem is independent of the thp policy question: even correct hugepage policy cannot perform on fragmented memory. Supports the compaction-awareness detections.
