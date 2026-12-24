# Wave: entry 1243 (2026-12-24)

## 1243. production memory fragmentation measured at scale: 23 percent of servers cannot allocate a single contiguous 2mb page; fragmentation sets in within the first hour — Contiguitas Meta fleet — https://kevinrsx.github.io/publications/contiguitas_isca23.pdf
- Grade: A (peer-reviewed, tens of thousands of production servers scanned)
- Bucket: fragmentation. Meta fleet-wide physical memory scans: 23% of servers lack contiguity for even one 2MB allocation, 59% for 32MB; 1GB pages practically impossible. Fragmentation sets in within the first hour after boot and — contradicting common assumption — shows little correlation with uptime. Hugepage allocation failure is the norm in production, not the exception: networking/RDMA pinned pages are increasingly unmovable culprits.
