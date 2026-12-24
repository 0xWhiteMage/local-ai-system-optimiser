# Wave: entry 1505 (2026-12-24)

## 1505. interrupt isolation achieves sub-0.5-microsecond response for 24 hours continuous versus 4-72 microseconds for preempt-rt alone — deterministic linux measurement — https://arxiv.org/html/2509.03855v3
- Grade: A- (controlled long-duration measurement)
- Bucket: os-noise. What full determinism looks like: complete interrupt isolation holds 390-470ns response over 24 continuous hours where PREEMPT_RT alone spans 4.1-72us. Linux jitter isn't one problem — it's a tail of rare kernel activities that each need individual elimination. The last microseconds cost the most infrastructure.
