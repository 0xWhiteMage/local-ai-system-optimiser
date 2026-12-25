# Wave: entry 1791 (2026-12-25)

## 1791. tp32 spends over 70 percent of gpu time in all-reduce communication while data parallelism adds none — scaling efficiency depends on whether groups are demand or kv bound — parallelism strategy measurement — https://arxiv.org/html/2612.17570
- Grade: A- (systematic performance modeling + benchmarking)
- Bucket: parallelism. Tensor parallelism's communication cost is quantified at scale: past a node it dominates everything. The correct parallel strategy depends on whether the deployment is demand-bound or kv-bound — measurable properties of the workload, not the hardware. Pipeline bubbles arise from unequal micro-batch durations: mixed prefill+decode batches create pipeline inefficiency independent of stage balance.
