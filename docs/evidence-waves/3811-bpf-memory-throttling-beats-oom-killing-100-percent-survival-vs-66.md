# Wave: entry 3811 (2026-12-26)

## 3811. throttling memory allocations through ebpf achieves 100 percent workload survival versus 66 percent with oom killing under identical pressure: graceful degradation beats binary termination — measurement — https://arxiv.org/html/2602.09345v1

- Grade: B+ (controlled measurement)
- Bucket: oom. Evidence bearing on oom tier alternatives: slowing memory-hungry processes rather than killing them preserves completion while protecting priority workloads at only 2.8 percent overhead — kernel-integrated enforcement is precise within 2.3 percent. The binary kill-or-not choice is a false dichotomy. Oom outcomes are policy-designable.
