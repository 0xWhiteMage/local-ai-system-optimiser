# Wave: entry 2183 (2026-12-25)

## 2183. cache-resident inference worth 2-11.5x tpot on gb-scale llc cpus: conventional execution pays synchronization at every operator boundary — weight-attention decoupling required — measurement — https://arxiv.org/html/2606.25353
- Grade: A- (prototype measurement)
- Bucket: cpu-inference. The cache-hierarchy exploitation frontier: models fitting in aggregate last-level cache can run at cache bandwidth instead of dram — but only with execution organized around residency. Conventional operator-centric execution wastes it in synchronization. Explains why cpu inference underperforms cache-size arithmetic: the bandwidth is there, the execution model wastes it. Engine-owned but a real 10x direction.
