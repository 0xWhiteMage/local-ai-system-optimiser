# Wave: entry 1283 (2026-12-24)

## 1283. frequency scaling benefits prefill but decode gains are capped by external memory bandwidth — sram-frequency tradeoff study — https://arxiv.org/abs/2512.22066
- Grade: A- (peer-reviewed-preprint quantitative exploration)
- Bucket: frequency-scaling. The frequency-benefit asymmetry formalized: raising operating frequencies reduces prefill latency (compute-bound) but decode improvements cap at external memory bandwidth — beyond the bandwidth ceiling, additional frequency is pure power cost with zero latency benefit. The crossover point is architecture-and-model specific, quantifying when clock reduction is free.
