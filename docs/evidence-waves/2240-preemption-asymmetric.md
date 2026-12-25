# Wave: entry 2240 (2026-12-25)

## 2240. preemption memory overhead grows as requests near completion: optimal policy limits preemption late in execution — theoretical and measured — https://proceedings.iclr.cc/paper_files/paper/2025/file/9eb8b5ccb0de594a16548f7c058fdadf-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: serving-config. The preemption-policy structure: preempting a nearly-finished request wastes its accumulated kv — the cost is asymmetric in execution progress. Size-based scheduling must be length-aware and progress-aware simultaneously. Another serving-truth that doesn't transfer naively: classical srpt assumes cheap context switching that llm serving violates.
