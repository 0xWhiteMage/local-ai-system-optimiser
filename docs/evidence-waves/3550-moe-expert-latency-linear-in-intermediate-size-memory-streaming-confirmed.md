# Wave: entry 3550 (2026-12-26)

## 3550. moe expert mlp decode latency scales approximately linearly with expert intermediate dimension across batch sizes — 0.77 to 6.35 ms — confirming expert execution is weight-streaming bound — measurement — https://doi.org/10.1145/3805621.3807659

- Grade: B+ (controlled measurement)
- Bucket: moe. The expert-cost structure quantified: expert latency is a pure function of bytes read because decode arithmetic intensity is too low to hide memory — expert count and width are memory-capacity decisions not just quality decisions. The moe serving tax decomposes into reading more weight bytes per token than dense equivalents.
