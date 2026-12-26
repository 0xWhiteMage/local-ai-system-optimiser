# Wave: entry 3791 (2026-12-26)

## 3791. thp sometimes outperforms static hugetlbfs preallocation because libhugetlbfs cannot map stack memory which is tlb-sensitive: static allocation has coverage gaps dynamic allocation fills — measurement — https://arxiv.org/abs/2011.12092

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The static-versus-dynamic hugepage tradeoff documented: pre-allocated hugetlbfs is the safe controlled option yet provides inferior coverage for workloads whose tlb pressure lives in non-heap memory — neither mechanism dominates universally. Static hugepages guarantee availability while transparent ones guarantee coverage. The choice is workload-memory-layout dependent.
