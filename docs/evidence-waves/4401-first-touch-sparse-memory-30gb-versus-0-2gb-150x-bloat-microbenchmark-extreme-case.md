# Wave: entry 4401 (2026-12-26)

## 4401. linux first-touch policy consumes 30gb for sparse memory access versus 0.2gb with thp disabled a 150x bloat in the extreme case: underutilized hugepages create pathological memory amplification — measurement — https://usenix.org/system/files/atc20-zhu-weixi_0.pdf

- Grade: A- (peer-reviewed measurement, ATC)
- Bucket: linux-memory. The extreme bloat quantified: sparse access patterns amplified 150x by thp making memory usage unpredictable by orders of magnitude — thp bloat is unbounded. Sparse is pathological. Memory prediction impossible.
