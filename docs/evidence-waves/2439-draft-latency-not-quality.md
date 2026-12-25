# Wave: entry 2439 (2026-12-25)

## 2439. speculative decoding performance depends on draft latency not draft quality: language modeling capability does not correlate with speedup — 350 experiment study — peer-reviewed — https://aclanthology.org/2025.naacl-long.328.pdf
- Grade: A (peer-reviewed, 350 experiments)
- Bucket: inference-architecture. The draft-selection science: the draft's autoregressive multi-step decoding is the bottleneck, so latency dominates quality in the speedup equation. Counterintuitive — a worse but faster draft beats a better slower one. Hardware-efficient draft design yields 111 percent higher throughput. Speculative decoding tuning is a latency-engineering problem, not a modeling problem.
