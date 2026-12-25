# Wave: entry 1864 (2026-12-25)

## 1864. uvm oversubscription costs 3x batch time immediately and erases interconnect advantage: eviction spans three memory locations because host memory is the hard-coded destination — demand paging analysis — https://dl.acm.org/doi/10.1145/3632953
- Grade: A (peer-reviewed fine-grain analysis)
- Bucket: memory-management. The eviction mechanism dissected: once oversubscribed, every migration pays eviction-first, and gpu-gpu transfers route through host memory because the driver hard-codes the destination. Nvlink versus pcie stops mattering entirely — the eviction cost is the same on both, so total times converge. Working-set sizing is the only real control: oversubscription is a cliff not a slope, and the cliff is steeper than the 24% average suggests because thrashing workloads crash entirely at 150%.
