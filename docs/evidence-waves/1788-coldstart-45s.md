# Wave: entry 1788 (2026-12-25)

## 1788. cold-start ttft measured exceeding 45s for 7b and 80s for 13b models on commodity gpus; systematic warm-start techniques cut 42-68 percent — imcet measurement — https://doi.org/10.1109/imcet69180.2026.11503728
- Grade: A- (controlled measurement)
- Bucket: serving-reliability. Cold-start latency is an sla-relevant magnitude on commodity hardware — scaling events, deployments, and fault recovery all pay it. For homelab operators: the first inference after a restart is measuring a different system than steady-state, so benchmark comparisons across restarts need warm-up discipline.
