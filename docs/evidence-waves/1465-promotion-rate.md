# Wave: entry 1465 (2026-12-24)

## 1465. khugepaged promotion is rate-limited to 8 superpages per 10 seconds by default: each promotion blocks the 2mb region and causes tlb shootdowns — superpage management analysis — https://usenix.org/system/files/atc20-zhu-weixi_0.pdf
- Grade: A (peer-reviewed comprehensive analysis)
- Bucket: hugepages. The promotion bottleneck quantified: khugepaged defaults throttle promotion to 1.6MB/s because each promotion blocks access to the 2MB region, causes TLB shootdowns, and pollutes caches. Hugepage availability after startup isn't just fragmentation-limited — it's promotion-rate-limited. A 40GB inference model would take hours to fully promote through the background thread: hugepage strategies that depend on async promotion silently never arrive.
