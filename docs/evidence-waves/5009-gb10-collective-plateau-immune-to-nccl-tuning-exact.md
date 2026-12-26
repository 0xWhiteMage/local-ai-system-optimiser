# Wave: entry 5009 (2026-12-26)

## 5009. three nccl tuning attempts land within 1 percent of each other at the 24 gbps plateau making the collective bandwidth limit structural not configurable — measurement — https://github.cnmirror.space/evanwtf/local-llm/issues/646

- Grade: B+ (controlled measurement)
- Bucket: gb10. The tuning immunity: nccl knobs cannot fix the host-staging bottleneck making multi-node gb10 parallelism bounded by architecture not configuration — structural ceiling. not tunable.
