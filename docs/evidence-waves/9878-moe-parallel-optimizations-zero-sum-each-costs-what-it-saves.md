# Wave: entry 9878 (2026-12-26)

## 9878. SP-ECO analysis of expert-parallel MoE decoding across 8-32 devices on production traces: existing optimisations improve one factor at the expense of another — sharing execution units between communication and matrix multiplication throttles HBM bandwidth, while splitting tokens across duplicated hot experts triggers extra weight reads and pads fixed-size hardware tiles — a zero-sum structure in which each optimisation costs what it saves elsewhere. Spatial partitioning with dedicated communication EUs escapes the tradeoff, reducing MoE layer latency up to 29.1% and end-to-end TPOT by 10.8-11.7% at 516.7k tok/s. MoE serving bottlenecks are jointly determined by weight reads, pipeline stalls, and hardware tile quantization: optimising any one in isolation displaces cost into the others. Tile-quantization effects — invisible in algorithmic analysis — are first-order in production. Single-kernel execution schemes that respect the hardware tile structure beat smarter scheduling over mismatched abstractions. https://arxiv.org/abs/2612.16465

- Grade: A-
- Bucket: measurement-validity
