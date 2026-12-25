# Wave: entry 2052 (2026-12-25)

## 2052. thp benefits negated under memory offloading: khugepaged refuses to promote ranges with more than 64 swapped pages — dtlb benefits evaporate exactly under pressure — measured analysis — https://dl.acm.org/doi/pdf/10.1145/3830422.3830432
- Grade: A- (controlled measurement)
- Bucket: memory-hugepages. A structural finding: thp's benefits and memory pressure are mutually exclusive by design — the promotion daemon refuses exactly the ranges that offload, so under the memory pressure where inference hosts operate, thp delivers nothing while still costing scan cpu. The benefit window is initialization-time fault-in only. Sharpens the case that thp value is workload-and-pressure-dependent, not a static win.
