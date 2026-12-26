# Wave: entry 3635 (2026-12-26)

## 3635. placing kv matrices in ddr while keeping weights in high-bandwidth memory yields 3.1x inference performance versus naive placement: tier assignment determines the bottleneck not aggregate bandwidth — measurement — https://arxiv.org/html/2604.11128v1

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The heterogeneous-memory placement sensitivity quantified: the same aggregate bandwidth delivers 4 versus 12.5 tokens-per-second depending on which data lives where — memory system design is a data-placement problem. Inference performance depends on memory hierarchy utilization not just capacity or total bandwidth.
