# Wave: entry 6571 (2026-12-26)

## 6571. controlled measurement finds glibc holding 100 percent of freed small allocations as rss with malloc trim recovering almost nothing making resident memory readings systematically overstate live memory usage — controlled measurement — https://techbobby.com/python-rss-stays-high-after-free-glibc-heap-slack-malloc-trim/

- Grade: B+ (controlled measurement)
- Bucket: memory evidence: rss overstates live memory because allocators retain freed memory making memory pressure measurement unreliable — memory evidence.
