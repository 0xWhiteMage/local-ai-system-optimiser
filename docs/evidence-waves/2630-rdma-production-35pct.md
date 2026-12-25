# Wave: entry 2630 (2026-12-25)

## 2630. rdma production deployment reduces mean latency 35.7 percent and p99 43.7 percent with 10.7 percent cpu reduction: matched load comparison at scale — measurement — https://arxiv.org/abs/2610.12815
- Grade: A- (production measurement)
- Bucket: network. The rdma benefit quantified in production: kernel bypass networking cuts both latency and cpu simultaneously — the cpu savings come from softirq and system time exactly as the mechanism predicts. Distributed inference clusters benefit proportionally to their communication intensity. Validates rdma capable interconnect value for multi node serving — the gb10 connectx hardware capability is meaningful.
