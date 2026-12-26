# Wave: entry 4108 (2026-12-26)

## 4108. apple neural engine achieves only 24 gb/s versus gpu 230 gb/s because it is dispatch-bound not memory-bound: gpu has 13x better bandwidth per watt on streaming making ane unsuitable for memory-bound inference — measurement — https://arxiv.org/abs/2611.19101

- Grade: A- (controlled measurement)
- Bucket: macos. The ane bandwidth ceiling measured: the neural engine is limited by its dispatch path not memory making it fundamentally unsuitable for memory-bandwidth-bound llm inference despite its efficiency reputation — ane efficiency is compute-efficiency not bandwidth-efficiency. Ane is dispatch-limited. Gpu is the bandwidth engine on apple silicon.
