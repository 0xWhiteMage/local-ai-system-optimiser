# Wave: entry 2955 (2026-12-26)

## 2955. amd epyc nps configuration vendor-documented: splitting sockets into numa nodes improves local access latency but requires system design attention to utilize all nodes — vendor documentation — https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-genoa-memory-performance-ww-en.pdf

- Grade: A (vendor documentation)
- Bucket: numa. The vendor-framed numa tradeoff: even the hardware manufacturer presents numa splitting as conditional — better latency inside nodes at the cost of cross-node penalties and utilization complexity. No default nps recommendation exists even from the vendor because the optimum is workload-shaped. Server numa bios configuration is an unavoidable decision, never a default.
