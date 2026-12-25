# Wave: entry 2239 (2026-12-25)

## 2239. preemption kv swapping accounts for 59.9 percent of p99 latency: stall time dominates tail in high-stress serving — measurement — https://arxiv.org/html/2411.18424
- Grade: A- (controlled measurement)
- Bucket: serving-config. The preemption cost quantified: kv cache io during preemption is not a minor tax — it composes most of the tail latency under stress. Iteration-level preemption trades median latency improvement for severe tail cost unless the swapping path is optimized. Relevant to local serving: interactive responsiveness techniques that involve preemption have a real measured cost structure.
