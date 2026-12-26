# Wave: entry 3492 (2026-12-26)

## 3492. scaling tensor parallelism across two nodes improves ttft 90 to 30 milliseconds while tpot degrades 0.86 to 11.56 milliseconds: prefill benefits from maximum parallelization regardless of interconnect but decode goes communication-bound — measurement — https://arxiv.org/html/2507.14392

- Grade: B+ (controlled measurement)
- Bucket: distributed. The phase-opposite tp scaling quantified on one config: the same parallelism degree is simultaneously a 3x ttft win and a 13x tpot loss — the correct tp degree depends on which phase dominates the workload. Cross-node tp is a prefill optimization and a decode pessimization. Replicates the earlier cross-boundary finding with the phase split.
