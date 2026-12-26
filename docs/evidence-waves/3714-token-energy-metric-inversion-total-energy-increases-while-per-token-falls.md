# Wave: entry 3714 (2026-12-26)

## 3714. extending output from 10 to 512 tokens reduces per-token energy 10x while total request energy increases 5x: token-normalized metrics systematically hide total cost making efficiency claims misleading — measurement — https://arxiv.org/html/2608.28044

- Grade: B+ (controlled measurement)
- Bucket: power-thermal. The energy accounting inversion documented: fixed costs amortize over more tokens so per-token energy falls while total energy rises — optimizing per-token metrics can increase actual consumption. Energy-aware serving requires joint request-and-token optimization. Metric choice determines whether optimization helps or harms.
