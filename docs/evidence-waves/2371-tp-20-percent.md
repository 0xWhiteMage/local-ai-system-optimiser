# Wave: entry 2371 (2026-12-25)

## 2371. tensor-parallel communication overhead reaches 20 percent even on nvlink: overlap techniques off by default because small iteration workloads decompose poorly — mlsys — https://proceedings.mlsys.org/paper_files/paper/2026/file/73ba81c7b25134a559c8a9c39ec1a4c3-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: distributed. The tp-overhead magnitude on the best interconnect: even nvlink doesn't make communication free. Low-latency serving keeps iterations small — exactly the regime where overlap fails. The communication tax on tp is structural for interactive serving, matching the gb10 cluster evidence. Parallelism decisions are latency-regime decisions.
