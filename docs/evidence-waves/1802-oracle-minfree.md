# Wave: entry 1802 (2026-12-25)

## 1802. oracle vendor guidance: min_free_kbytes too low starves allocation bursts and even the reclaim path itself; too high reserves memory and runs kswapd longer — tuning requires evidence of suboptimality — vendor documentation — https://blogs.oracle.com/linux/linux-swapping-faq
- Grade: A- (vendor documentation)
- Bucket: memory-management. Vendor guidance with both-direction failure modes: reclaim itself needs memory to migrate pages, so an exhausted reserve deadlocks the mechanism meant to relieve pressure. The correct tuning posture is evidence-triggered: watermarks are a measured-burst-sizing problem, not a universal bump. Notably 'not advisable to tune unless there is evidence' — vendor-aligned with the project's evidence-gated posture.
