# Wave: entry 2886 (2026-12-26)

## 2886. llama.cpp rpc output placement determines network traffic 18x: default placement moves 1017 kb per token versus 57 kb with output on main host — viability at bandwidth constraint flips — measured with delay proxy — https://github.com/ggml-org/llama.cpp/pull/24122

- Grade: B+ (controlled measurement)
- Bucket: networking. Distributed inference traffic is a placement decision: moving one layer changes per-token network bytes 18-fold, and viability at constrained bandwidth flips entirely. Rpc distributed inference is feasible exactly when the traffic-critical tensors are placed correctly — the framework default is the worst case. Distributed local inference is a network-budget arithmetic before it is a compute question.
