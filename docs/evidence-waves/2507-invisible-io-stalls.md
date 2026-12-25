# Wave: entry 2507 (2026-12-25)

## 2507. kernel io stalls invisible to standard profiling dominate cloud database latency: eliminating them improves throughput 23 percent and max latency 59 percent — ebpf measurement — https://arxiv.org/abs/2609.12597
- Grade: A- (measurement with ebpf analysis)
- Bucket: io-storage. The invisible-stall evidence: significant io performance loss is invisible to profiling tools — kernel-internal mechanisms, not application behavior. Standard diagnostics can't see the dominant cost. Validates measurement-tooling skepticism: absence of evidence in profiles is not evidence of absence. Io path layout (dedicated devices) is a measurable performance decision.
