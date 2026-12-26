# Wave: entry 4546 (2026-12-26)

## 4546. energy per token drops from 7.46 to 0.72 joules as output length increases from 10 to 512 tokens because fixed prefill and setup costs dominate making token energy a misleading metric — measurement — https://arxiv.org/abs/2608.28044

- Grade: B+ (controlled measurement, H100/H200)
- Bucket: serving. The energy accounting inversion documented: per-token energy is meaningless without output length context because fixed costs dominate short generations — token energy misleading. Fixed dominates. Length determines.
