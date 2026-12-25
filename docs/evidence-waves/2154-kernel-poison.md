# Wave: entry 2154 (2026-12-25)

## 2154. unmovable kernel memory makes compaction fail at hugepage granularity in most situations: kernel page placement taints user blocks permanently — os analysis — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371
- Grade: A (peer-reviewed os analysis)
- Bucket: memory-management. Why compaction can't fix fragmentation mechanized: a single pinned kernel page in a 2mb block poisons it forever — kernel allocations spread across user blocks over time, and anti-fragmentation degrades in busy long-running systems. The kernel's own memory placement is the fragmentation source. Structural evidence that the fragmentation problem has no runtime cure — prevention at boot or acceptance.
