# Wave: entry 1088 (2026-12-24)

## 1088. hugepages on CPU inference: 10x fewer TLB misses, only 2.5 percent more tokens; madvise equals always — ardecode — https://ardecode.github.io/llm/inference/benchmarking/2026/11/14/hugepages-cpu-inference/
- Grade: B+ (controlled rented-hardware benchmark, load generator pinned, warmup controlled)
- Bucket: thp-inference. vLLM CPU inference on Granite Rapids with a 35 GiB KV cache: hugepages cut TLB misses 10x but gained only 2.4-2.6% throughput, zero TTFT change, and madvise matched always — TLB pressure is real but not the bottleneck, and system-wide always buys nothing over madvise for inference.
