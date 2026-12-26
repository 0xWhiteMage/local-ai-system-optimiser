# Wave: entry 3932 (2026-12-26)

## 3932. decode-sized tensor-parallel messages achieve only 150 gb/s — 25 percent of theoretical nvlink bandwidth — because small messages cannot saturate the interconnect: fabric specs overstate decode reality — measurement — https://arxiv.org/pdf/2610.05305

- Grade: A- (controlled measurement)
- Bucket: serving. The nvlink utilization gap quantified: decode communication is latency-dominated small-message traffic that never approaches link bandwidth — tensor parallelism costs are worse than bandwidth arithmetic suggests. Interconnect specifications mislead for decode. Tp scaling is small-message-limited.
