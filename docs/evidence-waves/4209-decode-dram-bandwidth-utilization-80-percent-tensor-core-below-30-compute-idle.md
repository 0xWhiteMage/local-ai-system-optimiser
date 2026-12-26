# Wave: entry 4209 (2026-12-26)

## 4209. decode dram bandwidth utilization remains close to 80 percent while tensor core activity stays below 30 percent: decode is bandwidth-saturated with idle compute confirming memory as the sole bottleneck — measurement — https://arxiv.org/abs/2607.29575

- Grade: A- (controlled measurement)
- Bucket: serving. The decode bottleneck confirmation quantified: memory bandwidth approaches saturation while compute is mostly idle during decode making bandwidth the sole scaling constraint — decode memory is saturated. Compute is idle. Bandwidth is everything.
