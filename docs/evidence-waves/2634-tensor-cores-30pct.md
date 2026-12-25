# Wave: entry 2634 (2026-12-25)

## 2634. gpu serving execution far from compute limits: tensor core activity below 30 percent while dram read bandwidth at 80 percent — memory bound confirmed at production batch — measurement — https://arxiv.org/html/2607.29575
- Grade: A- (controlled measurement)
- Bucket: hardware. The memory bound inference evidence direct at serving scale: even at large batch the compute units idle while memory bandwidth runs hot. Confirms decode bandwidth binding extends through the whole operating range — throughput saturation is memory saturation. Compute capability marketing misleads for serving capacity planning.
