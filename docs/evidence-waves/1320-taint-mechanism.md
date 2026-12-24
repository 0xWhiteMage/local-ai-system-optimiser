# Wave: entry 1320 (2026-12-24)

## 1320. kernel anti-fragmentation fails by single pages: 80 percent of user blocks tainted, most by fewer than 10 percent kernel content — hugepage protection analysis — https://dl.acm.org/doi/pdf/10.1145/2967360.2967371
- Grade: A (peer-reviewed kernel mechanism analysis)
- Bucket: fragmentation. Why fragmentation is persistent: a single unmovable kernel page anywhere in a 2MB block permanently disqualifies it for hugepages — measured 80% of user blocks tainted, over 90% by less than 10% kernel content. Fragmentation is not a memory-pressure problem but a placement-contamination problem: free memory can coexist with zero hugepage availability.
