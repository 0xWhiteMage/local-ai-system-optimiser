# Wave: entry 3743 (2026-12-26)

## 3743. default linux memory tiering leaves only 22 percent of accesses in fast memory for file-heavy workloads causing 16.5 percent throughput loss: reactive demotion fails to maintain placement — measurement — https://symbioticlab.org/publications/files/tpp:asplos23/tpp-asplos23.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The default-tiering failure documented: without active demotion the fast tier fills with cold file pages so hot anonymous pages allocate to slow memory permanently — placement is path-dependent and self-perpetuating. Web workloads suffer 44x slowdowns during memory-pressure transitions. Tiering requires active management the kernel does not provide.
