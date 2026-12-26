# Wave: entry 3921 (2026-12-26)

## 3921. dram row buffer conflicts cost at least double the latency of ordinary misses because conflicting requests must wait for precharge: memory contention mechanics quantified — measurement — https://people.inf.ethz.ch/omutlu/pub/Workload-DRAM-Interaction-Analysis_sigmetrics19_pomacs19.pdf

- Grade: A (sigmetrics measurement)
- Bucket: linux-memory. The dram contention mechanism quantified: multithreaded memory interference is not just bandwidth sharing — access-pattern collisions in row buffers multiply latency beyond fair-share arithmetic. Memory interference is pattern-dependent not just volume-dependent. Bank conflicts explain superlinear degradation.
