# Wave: entry 4224 (2026-12-26)

## 4224. offloading just three gpu layers cuts decode throughput by roughly a third while near-total offloading costs 84-88 percent throughput for 2.54x context extension: offload cost is disproportionate to benefit — measurement — https://kth.diva-portal.org/smash/get/diva2:2109971/FULLTEXT01.pdf

- Grade: A- (controlled measurement)
- Bucket: serving. The offload cost quantified: even minimal offloading causes disproportionate decode degradation making partial offload a losing trade for interactive use — offload cost is nonlinear. Three layers cost a third. Full offload is nearly fatal.
