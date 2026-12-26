# Wave: entry 3180 (2026-12-26)

## 3180. vllm pagedattention decode kernel incurs up to 2.8x higher latency than flashattention-2 kernels on identical workloads: engine kernel quality gaps persist in production stacks — measurement — https://arxiv.org/html/2405.04437v3

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The engine-internals variance quantified: even the dominant serving engine leaves multiples on the table in kernel implementation — framework selection within an engine matters as much as engine selection. Decode performance is implementation-dependent at every level: model, engine, kernel, hardware all multiplicative. Another replication that benchmark numbers are configuration-specific, not hardware truths.
