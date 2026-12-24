# Wave: entry 1133 (2026-12-24)

## 1133. phase-aware llm storage: io_uring best for inference latency, gpudirect for training throughput — ACM POMACS — https://dl.acm.org/doi/10.1145/3788106
- Grade: A (peer-reviewed, 25,000+ configurations measured, production traces)
- Bucket: storage-datapath. Systematic datapath evaluation across 25k configurations: inference small-random-IO favours io_uring for latency; pre-training/fine-tuning sequential bulk favours GPUDirect Storage for throughput-per-core — storage datapath choice is pipeline-phase dependent, and CPU efficiency (GB/s per core) is the key differentiator among CPU-mediated paths.
