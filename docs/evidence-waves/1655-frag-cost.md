# Wave: entry 1655 (2026-12-24)

## 1655. fragmentation degrades application performance 50-500 percent through failed or delayed hugepage creation: file cache and page reclaim are major contributors because they obliviously shatter contiguous memory — production characterization — https://arxiv.org/html/2401.03523
- Grade: A- (production measurement, 248 machines)
- Bucket: memory-management. The cost side quantified: fragmentation costs 50-500% through the hugepage channel alone, and the kernel's own file cache and reclaim systems are major fragmenters — breaking contiguous regions without awareness. The OS works against its own hugepage optimization. Validates khugepaged-rate-limit findings and the madvise-over-always tiering from the mechanism side.
