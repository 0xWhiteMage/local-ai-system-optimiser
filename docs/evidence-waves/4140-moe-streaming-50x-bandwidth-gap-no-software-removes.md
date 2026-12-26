# Wave: entry 4140 (2026-12-26)

## 4140. usable moe streaming at 10 tok/s requires 120 gb/s but nvme delivers 2.4 gb/s a 50x shortfall that no software removes: storage bandwidth is the hard wall for offloaded inference — measurement — https://arxiv.org/abs/2608.18261

- Grade: A- (pre-registered measurement study)
- Bucket: serving. The streaming bandwidth wall quantified: decode bytes per token times target rate exceeds storage bandwidth by 50x making offloaded inference fundamentally storage-limited not software-limited — offload feasibility is arithmetic. The bandwidth gap is physics. Storage speed determines offload viability.
