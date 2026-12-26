# Wave: entry 2867 (2026-12-26)

## 2867. reducing active experts 8 to 4 increases throughput 6 percent at batch 32 but changes answering behavior: routing gain and stopping interact in reasoning moes — measurement — https://arxiv.org/abs/2612.20396

- Grade: B+ (measurement)
- Bucket: serving-moe. The routing-depth trade quantified: fewer active experts speeds decode directly but the model's reasoning behavior changes — throughput knobs are quality knobs in reasoning models. Speed-quality trades in moe are configuration-accessible: the operator can buy tokens per second with reasoning depth. Whether the trade is worth it is workload-dependent — again.
