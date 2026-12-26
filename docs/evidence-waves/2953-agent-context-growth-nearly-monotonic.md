# Wave: entry 2953 (2026-12-26)

## 2953. coding agent context growth is positive in 99.6 percent of claude steps: agent workloads accumulate state monotonically with rare compaction — production trace characterization — https://arxiv.org/abs/2606.30560

- Grade: A- (peer-reviewed production traces)
- Bucket: serving. The agentic workload shape quantified: contexts ratchet upward step after step — memory pressure in agent serving grows monotonically within sessions unlike conversational workloads. Capacity planning for agents must model unbounded accumulation punctuated by compaction events, not steady-state turnover. The workload class determines the memory-pressure shape.
