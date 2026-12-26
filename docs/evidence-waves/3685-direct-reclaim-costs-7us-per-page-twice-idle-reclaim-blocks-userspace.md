# Wave: entry 3685 (2026-12-26)

## 3685. direct reclaim costs 7 microseconds per reclaimed page versus 3.5 for idle reclaim while blocking userspace: reclaiming 4x more per invocation reduces frequency making batching beneficial — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The direct-reclaim cost structure quantified: synchronous reclaim is twice as expensive per page and blocks the faulting thread while background reclaim is cheaper and concurrent — watermark tuning should prevent direct reclaim not just manage it. Reclaim batching amortizes fixed costs. Validates the watermark-headroom design.
