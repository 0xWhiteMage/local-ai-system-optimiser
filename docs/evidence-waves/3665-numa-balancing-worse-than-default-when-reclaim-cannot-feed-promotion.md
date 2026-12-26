# Wave: entry 3665 (2026-12-26)

## 3665. numa balancing performs worse than default linux when local node memory is low because scanning continues while promotion fails: throughput drops 17 percent with 42x slower reclamation than needed — measurement — https://arxiv.org/html/2206.02878v2

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The autonuma failure mode mechanized: the promotion machinery depends on reclamation supplying local free pages so memory pressure inverts the benefit into pure overhead — the corrective system has an operating envelope. Sampling costs 2 percent cpu even when accomplishing nothing. Workload-memory-state-shaped correctness again.
