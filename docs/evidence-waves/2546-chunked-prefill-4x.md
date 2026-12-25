# Wave: entry 2546 (2026-12-25)

## 2546. chunked prefill serving sustains 4x higher load than vllm under strict slo: decode piggybacked on chunked prefill eliminates the throughput latency tradeoff — osdi measurement — https://www.usenix.org/system/files/osdi24-agrawal.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: inference-architecture. Sarathi serve quantifies the scheduling architecture's magnitude: iteration level scheduling with chunked prefill multiplies sustainable load up to 6.3x on pipeline parallel deployments. The serving engine's scheduler is the largest controllable performance variable after hardware — engine selection evidence strengthened again. Prefill decode interference is a solved problem at the architecture level, not inevitable.
