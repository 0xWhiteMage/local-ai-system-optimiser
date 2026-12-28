# Wave: entry 9850 (2026-12-26)

## 9850. InstantInfer measurement and refactoring of vLLM cold starts: cold-start latency is dominated by sequential initialization and massive fine-grained I/O requests issued by complex software components — a cross-component coordination problem, not a weight-loading bandwidth problem — and correctness-preserving concurrent component execution accelerates cold starts by up to 7.2x robustly across diverse GPUs, workloads, and scales. Manual refactoring for concurrency is error-prone precisely because component interactions are implicit; a communicating-finite-automata abstraction makes the optimization opportunities systematic and provable. Cold-start latency is a software-architecture artifact: the hardware can load weights fast, but the initialization dependency graph was never designed, it accreted. Cold-start benchmarks that measure end time without decomposing the component graph misattribute the bottleneck to I/O bandwidth. https://arxiv.org/abs/2607.18957

- Grade: A-
- Bucket: measurement-validity
