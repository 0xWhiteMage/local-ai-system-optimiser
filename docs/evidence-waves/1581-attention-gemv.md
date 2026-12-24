# Wave: entry 1581 (2026-12-24)

## 1581. attention decode arithmetic intensity is below 1: the kv cache read dominates and redundant system-prompt reads multiply across the batch — relayattention analysis — https://aclanthology.org/2024.acl-long.270.pdf
- Grade: A (peer-reviewed)
- Bucket: attention-mechanics. Why decode attention is hopeless for compute acceleration: two GEMVs per request with arithmetic intensity under 1 — pure memory movement. Worse, shared system-prompt KV entries are re-read from DRAM once per batched request — redundancy multiplying with batch size. Serving optimizations that deduplicate shared-prefix reads attack the bandwidth directly: memory-access reduction is the only lever in this regime.
