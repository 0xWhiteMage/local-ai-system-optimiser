# Wave: entry 9353 (2026-12-26)

## 9353. Agent serving admission control is first-order: each replica is a stateful stream whose context grows over time, and many concurrent streams exhaust fixed KV memory hitting the memory wall so the entire batch slows; pacing admission with leader-follower checkpoint forking cuts batch completion time 20% and yields 1.36x solves per lane-hour at identical concurrency caps — when you start agents matters as much as how many. https://arxiv.org/abs/2611.35172

- Grade: A
- Bucket: memory-hierarchy
