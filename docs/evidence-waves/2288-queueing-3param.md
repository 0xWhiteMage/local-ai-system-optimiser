# Wave: entry 2288 (2026-12-25)

## 2288. queueing model of llm serving predicts latency within 5-16 percent using three parameters: baseline iteration overhead, per-token compute, per-token kv access — validated — https://arxiv.org/html/2609.20957
- Grade: A- (validated model)
- Bucket: serving-config. Serving latency is now mathematically tractable: three measurable parameters predict ttft/itl well enough for autoscaler control. The decomposition itself is the insight — iteration cost splits into fixed overhead plus per-token terms that scale differently with batch. Capacity planning can be calculation rather than experiment once the three parameters are measured on your hardware.
