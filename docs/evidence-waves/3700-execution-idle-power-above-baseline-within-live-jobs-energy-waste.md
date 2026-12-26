# Wave: entry 3700 (2026-12-26)

## 3700. gpus remain allocated with programs resident yet near-zero visible activity while power stays substantially above baseline: execution-idle energy is waste inside running jobs not just between them — measurement — https://arxiv.org/html/2604.04745v1

- Grade: B+ (production cluster measurement)
- Bucket: power-thermal. The execution-idle state documented: energy accounting that assumes active-or-idle misses the third state where allocation is held but work is not happening — utilization metrics hide energy waste within jobs. Cluster energy optimization requires idle-state detection not just scheduling. Power does not imply progress.
