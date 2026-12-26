# Wave: entry 4404 (2026-12-26)

## 4404. hugepage fragmentation reaches 2.15x versus 1.03x with base pages in production c++ server workloads because allocators cannot move objects once placed — measurement — https://dl.acm.org/doi/pdf/10.1145/3373376.3378525

- Grade: A- (production measurement, ASPLOS)
- Bucket: linux-memory. The fragmentation amplification documented: hugepages double memory fragmentation because non-moving allocators cannot compact making thp a capacity cost — hugepages fragment 2x. Objects immovable. Capacity halved.
