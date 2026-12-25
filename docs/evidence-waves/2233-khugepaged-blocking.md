# Wave: entry 2233 (2026-12-25)

## 2233. khugepaged promotion blocks all accesses to the region while it copies: page faults stall inside the 2mb region during preparation — mechanism analysis — https://usenix.org/system/files/atc20-zhu-weixi_0.pdf
- Grade: A (peer-reviewed mechanism analysis)
- Bucket: memory-management. Why thp causes latency spikes mechanized: promotion is not transparent at all — the kernel blocks the entire region, destroys existing mappings, copies page by page, then installs. Applications stall for the duration. The linux design prioritizes eventual hugepage formation over latency always. Detailed confirmation of the compaction-stall evidence with the precise mechanism.
