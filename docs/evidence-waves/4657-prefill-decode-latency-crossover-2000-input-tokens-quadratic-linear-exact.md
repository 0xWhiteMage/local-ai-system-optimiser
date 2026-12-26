# Wave: entry 4657 (2026-12-26)

## 4657. the prefill-decode latency dominance crossover occurs around 2000 input tokens because prefill scales quadratically while decode scales linearly making bottleneck identification input-length-dependent — measurement — https://arxiv.org/pdf/2512.01644

- Grade: B+ (controlled measurement, multi-model)
- Bucket: serving. The phase dominance crossover exact: short-input serving is decode-dominated and long-input prefill-dominated with the transition around 2k tokens making optimization targeting input-length-conditional — crossover at 2k. workload-shaped. no universal target.
