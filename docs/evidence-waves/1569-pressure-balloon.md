# Wave: entry 1569 (2026-12-24)

## 1569. memory-pressure-aware ballooning recovers most virtualization memory overhead: 13.2 percent geomean speedup versus pressure-oblivious approaches — mpa evaluation — https://dl.acm.org/doi/pdf/10.1145/2818950.2818967
- Grade: A (peer-reviewed)
- Bucket: virtualization. Memory overcommit needs pressure-awareness: ballooning that's blind to the host's memory-pressure regime imposes unnecessary costs — pressure-aware allocation achieves near-unconstrained performance with 13.2% geomean improvement. Same lesson as PSI and the watermark evidence: memory management decisions need the pressure signal, not just the capacity numbers.
