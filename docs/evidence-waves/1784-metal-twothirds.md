# Wave: entry 1784 (2026-12-25)

## 1784. metal recommends a gpu working set of two-thirds physical memory — exceeding it pages the weights decode streams, collapsing speedup 2.9x to 0.84x; residency cost follows buffer count not bytes — metalsparse measurement — https://arxiv.org/abs/2611.14545
- Grade: A- (systems measurement on apple silicon)
- Bucket: apple-unified-memory. Direct corroboration of the macgpu wired-limit design from the kernel-engineering side: Metal itself budgets two-thirds of physical memory, and exceeding it is catastrophic rather than gradual. And a new mechanism: residency cost follows BUFFER COUNT not bytes — allocation structure matters independent of footprint. The wired-limit sysctl exists precisely because hitting the paging boundary is a cliff, and engine designers now budget against Metal's own counters exactly as the project advises.
