# Wave: entry 3309 (2026-12-26)

## 3309. close to 20 percent of execution cycles on meta 64gb webservers go to handling tlb misses when using 4k pages: hugepages are becoming necessity not optimization — measurement — https://lkml.iu.edu/hypermail/linux/kernel/2304.2/03147.html

- Grade: B+ (production measurement, kernel maintainer)
- Bucket: linux-memory. The tlb-coverage cost quantified at fleet scale: memory capacity growth has outrun tlb coverage — a fifth of all cpu cycles buy nothing but address translation. This is the strongest positive thp evidence class, but the benefit requires hugepages to actually form — fragmented systems cannot deliver it. The 20 percent tax is what thp could save if allocation succeeds.
