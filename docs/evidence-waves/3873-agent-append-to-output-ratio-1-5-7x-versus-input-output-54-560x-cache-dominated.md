# Wave: entry 3873 (2026-12-26)

## 3873. agent workloads show input-to-output ratios of 54-560x but append-to-output ratios of only 1.5-7x: the vast majority of input is reused prefix making raw ratios misleading — measurement — https://arxiv.org/html/2605.26297

- Grade: A- (production characterization)
- Bucket: serving. The agent workload shape corrected: cached input dominates per-turn volume with hit rates 85-99 percent — agent serving economics are prefix-cache economics not prefill economics. Raw input-output ratios mischaracterize the workload as prefill-heavy when it is actually reuse-heavy. Capacity planning on raw ratios overprovisions compute.
