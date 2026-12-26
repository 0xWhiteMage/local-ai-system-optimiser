# Wave: entry 3421 (2026-12-26)

## 3421. single-threaded performance never degrades more than 20 percent even when all memory accesses are remote: the remote-access penalty alone is modest compared to congestion effects — measurement — https://dl.acm.org/doi/fullHtml/10.1145/2814328

- Grade: A (peer-reviewed measurement)
- Bucket: numa. The numa penalty decomposed: pure remote access costs little — the real damage comes from congestion on interconnects and controllers when multiple threads compete. Explains the numactl-nearly-worthless finding: locality matters through congestion not latency. Placement policy should target contention not distance.
