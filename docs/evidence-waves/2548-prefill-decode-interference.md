# Wave: entry 2548 (2026-12-25)

## 2548. prefill decode interference is the central serving problem: batching long prefills with decodes forces an impossible throughput latency tradeoff — osdi analysis — https://www.usenix.org/system/files/osdi24-agrawal.pdf
- Grade: A (peer-reviewed analysis)
- Bucket: inference-architecture. The mechanistic core of serving performance: prefill is compute bound, decode is memory bound, batching them naively wastes one or the other. The interference is structural — every serving engine must pick a compromise or solve it architecturally. Explains why engine benchmarking results diverge across workload mixes: the compromise each engine picked shows up differently per workload shape.
