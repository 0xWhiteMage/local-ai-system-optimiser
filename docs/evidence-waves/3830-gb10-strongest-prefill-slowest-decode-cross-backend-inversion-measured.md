# Wave: entry 3830 (2026-12-26)

## 3830. the fastest edge inference box flips with workload: gb10 wins prefill but is slowest at decode while apple m4 max wins decode by 2.5x — measured cross-backend — https://papers.hanzo.ai/pdfs/hanzo-cross-backend-inference.pdf

- Grade: B+ (controlled cross-system measurement)
- Bucket: measurement. The workload-dependent hardware inversion measured on unified-memory systems: decode throughput is memory bandwidth divided by model bytes making it brutally honest — prefill-compute strength cannot compensate. No single box wins both regimes. Hardware selection is workload-mix-dependent.
