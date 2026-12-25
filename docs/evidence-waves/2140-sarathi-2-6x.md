# Wave: entry 2140 (2026-12-25)

## 2140. chunked prefill stall-free batching worth 2.6-6.9x within latency slos: prefill-decode interference is the binding constraint on throughput — sarathi-serve measurement — https://arxiv.org/pdf/2403.02310v1
- Grade: A (peer-reviewed measurement)
- Bucket: serving-config. The second-generation scheduling evidence: continuous batching alone isn't enough — prefill stalls decode within the batch. Chunking prefill into decode-sized pieces exploits decode's arithmetic-intensity slack. Scheduling sophistication is worth more throughput than hardware upgrades within slo constraints: the scheduler is the product.
