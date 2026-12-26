# Wave: entry 4069 (2026-12-26)

## 4069. tensor parallelism across nodes improves ttft to 30ms while degrading tpot to 11.56ms because decode allreduce frequency overwhelms compute gains on inter-node interconnects: parallelism degree is phase-dependent — measurement — https://arxiv.org/abs/2507.14392

- Grade: A- (controlled measurement)
- Bucket: serving. The cross-node tp asymmetry replicated: prefill benefits from maximum parallelism regardless of communication cost while decode becomes communication-bound making optimal parallelism degree dependent on workload phase composition — tp degree is a phase-matched decision. Decode is interconnect-sensitive. Parallelism helps prefill hurts decode.
