# Wave: entry 2926 (2026-12-26)

## 2926. padded or serial-prefill paths gain less than 30 percent, regress, or fail by concurrency 16 on apple silicon serving stacks: prefill implementation determines concurrency scaling more than hardware — serving measurement — https://arxiv.org/abs/2609.19169

- Grade: B+ (controlled measurement)
- Bucket: apple-silicon. The prefill-path bottleneck on unified memory: concurrency scaling is implementation-determined, not hardware-determined — stacks diverge 2.7x at identical hardware because of how they pad and serialize prefill. Engine selection dominates hardware tuning for concurrent apple serving. Another replication of engine-choice-as-first-order-variable.
