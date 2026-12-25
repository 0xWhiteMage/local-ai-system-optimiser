# Wave: entry 1865 (2026-12-25)

## 1865. oversubscription slowdown distribution is bimodal not smooth: some workloads lose 1 percent at 125 percent while others lose 99 percent or crash — page thrashing is the mechanism — unified memory measurement — https://link.springer.com/article/10.1007/s10723-023-09646-1
- Grade: A- (systematic measurement)
- Bucket: memory-management. Why averages mislead on oversubscription: the damage distribution is workload-structure-dependent — thrashing-prone access patterns collapse while streaming patterns barely notice. cudamalloc allocations are pinned and never evicted, so mixed allocation models have asymmetric exposure. Capacity planning must use the working set of the worst component, not the average — inference kv-cache growth patterns are exactly the thrashing-prone kind.
