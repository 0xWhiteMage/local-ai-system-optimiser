# Wave: entry 4168 (2026-12-26)

## 4168. nvlink theoretical 600 gb/s but measured bandwidth saturates at 250 gb/s during inference: interconnect specifications overstate achievable throughput 2.4x making tensor parallelism planning require measured not spec bandwidth — measurement — https://arxiv.org/pdf/2610.05305

- Grade: A- (controlled measurement)
- Bucket: serving. The interconnect spec gap quantified: tensor parallelism communication is limited by achieved bandwidth not spec bandwidth making scaling efficiency worse than theoretical — interconnect marketing is not interconnect performance. Spec bandwidth is fiction. Measured bandwidth is the constraint.
