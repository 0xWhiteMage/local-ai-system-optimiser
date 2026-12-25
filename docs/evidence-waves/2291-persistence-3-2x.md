# Wave: entry 2291 (2026-12-25)

## 2291. persistence mode off triples gpu task-restore latency: 21.63 vs 6.84 seconds — every gpu query reinitializes an idle gpu for about 2 seconds without persistence — measured — https://research.nodus-compute.ai/papers/several-models-per-gpu.pdf
- Grade: A- (controlled measurement)
- Bucket: nvidia. Fourth independent quantification of the persistence-mode cost, with a new mechanism detail: even read-only nvidia-smi-style queries reinitialize an idle gpu when persistence is off — a 2-second penalty per query. Monitoring itself becomes expensive without persistence. The project's recommended persistence target gains further cross-system validation; the mechanism insight (queries cost too) is new.
