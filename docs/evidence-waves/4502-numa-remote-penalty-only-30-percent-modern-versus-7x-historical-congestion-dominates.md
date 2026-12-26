# Wave: entry 4502 (2026-12-26)

## 4502. numa remote access penalty is only approximately 30 percent on modern hardware versus up to 7x on older systems while memory controller congestion can reach 1200 cycles versus 300 normal making congestion the dominant factor — analysis — https://cacm.acm.org/practice/challenges-of-memory-management-on-modern-n-uma-systems/

- Grade: A- (peer-reviewed analysis, CACM)
- Bucket: linux-memory. The numa penalty revision documented: remote access cost collapsed from 7x to 30 percent while congestion dominates making locality tuning guidance miscalibrated for modern machines — numa penalty only 30 percent. Congestion dominates. Locality less important.
