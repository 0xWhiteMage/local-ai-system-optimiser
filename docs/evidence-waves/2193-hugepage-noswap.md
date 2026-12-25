# Wave: entry 2193 (2026-12-25)

## 2193. hugepages cannot be swapped and cannot be overcommitted: requires memory-requirement planning — partial availability means fallback mixing — vendor documentation — https://www.ibm.com/docs/it/linuxonibm/pdf/lnz_perf_KVM-guest-backingHP.pdf
- Grade: A- (vendor documentation)
- Bucket: memory-management. The hugepage capacity-planning constraint documented: once committed, hugepage memory is out of the memory-management system entirely — no reclaim path exists. Overcommitting hugepages is a hard capacity reduction. For inference hosts: hugepages for kv cache are a permanent partition decision, not a flexible optimization. Cpu reduction of more than one full cpu documented benefit though — the trade is real in both directions.
