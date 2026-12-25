# Wave: entry 2005 (2026-12-25)

## 2005. speculative decoding optimum confirmed batch-and-architecture-dependent: 63 percent latency reduction at batch 1, degradation at batch 32 — optimal speculation length varies by gpu and model — controlled measurement — https://arxiv.org/pdf/2310.18813v1.pdf
- Grade: A- (controlled cross-batch measurement)
- Bucket: serving-config. The batch-size inversion replicated with architectural detail: speculation helps exactly when gpu utilization is spare (batch 1-4) and costs exactly when compute saturates — mechanism confirmed. Also documents optimal length varying by gpu architecture and model size simultaneously: a three-dimensional optimum that no static default can satisfy. Engine-owned, advisory-tier correct.
