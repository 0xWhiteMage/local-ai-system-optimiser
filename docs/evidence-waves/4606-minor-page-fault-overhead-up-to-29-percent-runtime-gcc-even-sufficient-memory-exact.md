# Wave: entry 4606 (2026-12-26)

## 4606. minor page fault handling overhead contributes up to 29 percent of application runtime for gcc even when sufficient memory is available making page fault cost a first-order kernel tax — measurement — https://dl.acm.org/doi/full/10.1145/3547142

- Grade: A- (peer-reviewed measurement, ACM TACO)
- Bucket: linux-memory. The minor fault cost quantified: even trivial faults cost up to 29 percent of runtime making allocation-heavy workloads pay kernel overhead independent of memory pressure — minor faults cost 29 percent. Always-on tax. gcc worst.
