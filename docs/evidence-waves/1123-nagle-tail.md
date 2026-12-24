# Wave: entry 1123 (2026-12-24)

## 1123. nagle disablement cuts token-gap tail 17x in gpu serving; kernel networking dominates per-request cost — bpf-gpu-server paper — https://eunomia.dev/_content-assets/docs/papers/bpf-gpu-server.pdf
- Grade: A- (3.4 million measured requests, controlled comparison on stock Linux)
- Bucket: serving-network. Across 3.4M measured requests: moving the serving loop into the kernel changed nothing, but disabling Nagle's algorithm cut the token-gap tail 17x and adding GPU slots cut completion tail 15x — both transport-independent. TCP_NODELAY is one of the few network tunables with measured tail-latency evidence for LLM serving; the rest of the kernel network path is not the bottleneck people assume.
