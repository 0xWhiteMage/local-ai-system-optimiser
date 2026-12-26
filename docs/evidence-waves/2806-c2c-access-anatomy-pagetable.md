# Wave: entry 2806 (2026-12-26)

## 2806. cpu-requested gpu memory access anatomy on grace-hopper: page tables live in cpu memory so translation crosses the coherent fabric — tlb behavior determines access cost — architecture analysis — https://dl.acm.org/doi/full/10.1145/3723851.3723853

- Grade: A- (peer-reviewed architecture analysis)
- Bucket: gb10-memory. The c2c access-cost mechanism: cpu reading gpu memory pays translation costs shaped by where page tables reside — tlb miss behavior, not raw link bandwidth, dominates small accesses. Coherent fabric bandwidth numbers describe bulk transfer, not random access — the same 450gb/s link has radically different cost depending on translation locality. Unified memory performance is a paging-systems question.
