# Wave: entry 4528 (2026-12-26)

## 4528. prefill latency scales 158x from 70m to 1.4b parameters on mobile while decode scales only 10x making prefill the edge bottleneck opposite to server-scale decode dominance — measurement — https://arxiv.org/pdf/2510.06126v1.pdf

- Grade: B+ (controlled measurement, mobile)
- Bucket: serving. The edge inversion documented: prefill dominates on memory-constrained devices making edge optimization fundamentally different from server optimization — prefill dominates edge. 158x scaling. Opposite of server.
