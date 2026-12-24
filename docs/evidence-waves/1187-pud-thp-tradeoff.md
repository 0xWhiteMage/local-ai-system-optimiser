# Wave: entry 1187 (2026-12-24)

## 1187. 1gb pud thp: memory access 34 percent faster but page faults 2.7x slower — lwn rfc measurement — https://lwn.net/Articles/1056924/
- Grade: A- (upstream RFC with controlled measurements)
- Bucket: hugepages. PUD-level 1GB THP measurements: random memory access improves 34% but page-fault time degrades 2.7x — allocating 1GB pages is expensive. Long-running inference pays the fault cost once at load and enjoys the access benefit per token; short-lived processes get the opposite. Hugepage benefit is workload-lifetime dependent.
