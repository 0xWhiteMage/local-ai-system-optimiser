# Wave: entry 1084 (2026-12-24)

## 1084. NUMA tensor replicas +20% decode +63% prefill on dual EPYC; hard partitioning costs 22% decode — llama.cpp discussion 32663 — https://github.com/ggml-org/llama.cpp/discussions/32663
- Grade: B+ (controlled same-machine comparison, replicated across single/dual instance)
- Bucket: numa. Tensor-level NUMA replicas with deterministic pinning gained 20% decode and 63% prefill on dual-EPYC MoE serving, while naive numactl socket partitioning LOST 22% decode — NUMA topology exploitation is highly design-sensitive, validating the project's refusal to automate NUMA policy.
