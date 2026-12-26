# Wave: entry 4249 (2026-12-26)

## 4249. huge pages comprise 84-86 percent of all large contiguous allocations in server workloads: contiguous memory demand is dominated by transparent hugepages not io or kernel structures — measurement — https://arxiv.org/abs/2401.03523

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The contiguous memory source quantified: hugepages dominate contiguous memory demand making fragmentation primarily a hugepage problem not a general memory problem — fragmentation is about hugepages. Thp is the demand. Other uses are minor.
