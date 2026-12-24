# Wave: entry 1378 (2026-12-24)

## 1378. copy-on-write avoidance depends on exclusive-mapping detection: folio accounting saves 26-68ns per page on fork and munmap — kernel mechanism measurement — https://www.usenix.org/system/files/atc24-hildenbrand.pdf
- Grade: A (peer-reviewed kernel analysis)
- Bucket: memory-management. Even the kernel's COW bookkeeping is per-page-costly: accurate folio accounting saves 26ns/page on fork and 68ns/page on munmap by avoiding unnecessary copy-on-write when memory is no longer shared. Small per-page overheads compound at inference-memory scale: a 100GB residency is 25 million pages of bookkeeping.
