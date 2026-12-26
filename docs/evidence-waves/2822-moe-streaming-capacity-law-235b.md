# Wave: entry 2822 (2026-12-26)

## 2822. serving a 235b moe from nvme on 32gb host: mean unique experts per 4-token window is 18.98 exceeding cache slots — identical consecutive expert sets only 0.26 percent of time — capacity-law measurement with routing traces — https://arxiv.org/abs/2612.15529

- Grade: B+ (measurement with open traces)
- Bucket: serving-moe. The streaming-moe arithmetic quantified: expert reuse across tokens is nearly zero, so cache sizing follows a capacity law — throughput scales directly with how many experts fit, and the demand distribution is measurable from routing traces. Extreme quantified endpoint: 0.29-0.38 tok/s is what streaming a 235b model from consumer nvme costs. Feasibility is not viability — capacity arithmetic decides before benchmarks do.
