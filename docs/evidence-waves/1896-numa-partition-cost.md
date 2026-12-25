# Wave: entry 1896 (2026-12-25)

## 1896. unnecessary numa partitioning hurts throughput up to 70 percent and stealing memory-intensive tasks hurts up to 58 percent: adaptive placement beats static strategies — column-store sensitivity analysis — https://www.vldb.org/pvldb/vol8/p1442-psaroudakis.pdf
- Grade: A (vldb systematic analysis)
- Bucket: numa. The numa tension quantified at scale: static partitioning — the standard practice — can cost 70% of throughput when it mismatches the workload, and work-stealing schedulers destroy locality for memory-intensive tasks. Neither static nor dynamic placement is universally right; the optimum is workload-adaptive, which no fixed os policy provides. More evidence against universal numa prescriptions.
