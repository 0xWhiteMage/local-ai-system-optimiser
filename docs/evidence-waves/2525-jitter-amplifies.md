# Wave: entry 2525 (2026-12-25)

## 2525. decode jitter amplifies in two directions: one slow iteration gives every batched stream a late token simultaneously — schedulers planning zero over budget iterations still jitter in measurement — production analysis — https://arxiv.org/abs/2611.18392
- Grade: A- (production analysis)
- Bucket: serving-config. The jitter amplification mechanism: decode steps are synchronized across the batch so any stall hits every user at once, and recurrence compounds across the generation. Even perfect planning can't eliminate jitter — measured iterations overrun plans. Tail latency in serving is partly irreducible system noise — capacity planning must provision for it.
