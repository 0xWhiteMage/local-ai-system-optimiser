# Wave: entry 2878 (2026-12-26)

## 2878. ibm documentation: huge pages cannot be swapped and cannot be overcommitted — mixed placement causes unintended memory pressure in 4k memory — requires planning and verification — vendor documentation — https://www.ibm.com/docs/it/linuxonibm/pdf/lnz_perf_KVM-guest-backingHP.pdf

- Grade: A (vendor documentation)
- Bucket: linux-memory. The hugepage inflexibility documented by a vendor: pinned unswappable memory is a commitment — partial availability causes fallback placement that creates pressure in the remaining page size class. The trade is explicit: cpu savings of more than one full core versus memory-management rigidity. Reserved hugepages are capacity removed from the reclamation system entirely.
