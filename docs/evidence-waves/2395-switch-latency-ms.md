# Wave: entry 2395 (2026-12-25)

## 2395. gpu frequency switching latency reaches hundreds of milliseconds in the worst case: gh200 max 477ms, quadro 350ms — target frequency determines latency more than source — measurement — https://arxiv.org/abs/2502.20075
- Grade: A- (measurement)
- Bucket: power-management. Even when the decision is made, the transition itself is slow: worst-case hundreds of milliseconds per switch. Dynamic clocking physically cannot track inference's phase changes — every alternation strands time in the wrong frequency state. The measured mechanism behind clock-locking benefits: the hardware's transition machinery is slower than the workload's phase period.
