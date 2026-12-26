# Wave: entry 4428 (2026-12-26)

## 4428. decode sm utilization is only 6.5-12.7 percent for dense models with mean 9.4 percent: decode underutilizes gpu compute by roughly 10x confirming memory-bound saturation — measurement — https://arxiv.org/abs/2609.12923

- Grade: B+ (controlled measurement, NCU)
- Bucket: serving. The compute underutilization quantified: decode uses less than 10 percent of compute capacity making compute-side optimization pointless for decode — compute idles 90 percent. Memory binds. Compute irrelevant.
