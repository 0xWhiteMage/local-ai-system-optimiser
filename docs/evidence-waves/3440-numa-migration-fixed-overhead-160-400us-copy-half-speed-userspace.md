# Wave: entry 3440 (2026-12-26)

## 3440. kernel page migration carries 160-400 microsecond fixed overhead and copies at only 1gb per second because the kernel cannot use optimized copy instructions: migration is structurally expensive — measurement — https://doi.org/10.1109/ipdps.2009.5161101

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The migration cost structure documented: locking and page-table manipulation dominate before any bytes move — small migrations never pay off. Explains why numa balancing hesitates and oscillates: the correction mechanism costs nearly as much as the error. Placement must be right early because fixing it is slow.
