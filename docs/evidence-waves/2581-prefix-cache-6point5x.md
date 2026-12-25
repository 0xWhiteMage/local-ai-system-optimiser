# Wave: entry 2581 (2026-12-25)

## 2581. prefix caching reduces ttft 6.5x at 8192 token shared prefix: reuse converts prefill cost into cache lookup, reuse on ttft nearly flat while reuse off scales linearly — h100 measurement — https://arxiv.org/html/2609.19657
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The prefix caching magnitude measured directly: order of magnitude ttft reduction in the long prefix regime where rag and agent workloads live. Engine cache capability is the single largest latency variable for agentic use. Cross runtime cache effectiveness statistically identical — the capability matters, the implementation less so.
