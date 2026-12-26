# Wave: entry 3442 (2026-12-26)

## 3442. when working set exceeds available memory huge pages deteriorate performance because 2mb hugepage swapping incurs considerably more overhead than base-page swapping even with background splitting — measurement — https://oslab.kaist.ac.kr/wp-content/uploads/esos_files/publication/conferences/international/3297280.3297425.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The thp pressure interaction documented: hugepages invert from benefit to harm exactly when memory gets tight — the swap path pays granularity costs 512x per operation. The feature degrades precisely in the regime where memory efficiency matters most. Another reason thp cannot be universal: its failure mode is pressure-shaped.
