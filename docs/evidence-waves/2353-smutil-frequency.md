# Wave: entry 2353 (2026-12-25)

## 2353. sm utilization depends on clock frequency: measured in cycles not time — same work reads differently at different clocks — production cluster analysis — https://dl.acm.org/doi/10.1145/3784828.3785156
- Grade: A- (production cluster analysis)
- Bucket: methodology. A hidden confound in gpu monitoring: sm utilization is cycle-normalized so frequency changes distort it independent of work done. Clock manipulation (ceilings, dvfs) changes utilization readings without changing throughput — monitoring interpretation requires frequency context. Utilization comparisons across different clock configurations are invalid. Explains part of the gpu-util-flat-during-regression mystery.
