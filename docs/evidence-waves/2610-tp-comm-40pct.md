# Wave: entry 2610 (2026-12-25)

## 2610. tensor parallel communication accounts for 30-40 percent of decode latency even on nvlink: three operating regimes latency bound then bandwidth bound — systematic characterization vllm a100 — https://arxiv.org/html/2610.05305
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The tp overhead quantified with kernel breakdowns: even on the fastest interconnect, collective communication is a third of decode time. Small batch decode operates in the latency bound regime where message size barely matters — startup coordination dominates. Tensor parallelism costs are structural not incidental — replication of the tp scaling skepticism evidence with precise magnitude.
