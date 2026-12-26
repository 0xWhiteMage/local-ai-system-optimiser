# Wave: entry 3598 (2026-12-26)

## 3598. context parallelism communicates only on attention layers while tensor parallelism communicates on every linear layer: cp achieves 93 percent efficiency at million-token prefill even on tcp interconnects — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/78834433edc3291f4c6cbbd2759324db-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: distributed. The cp communication advantage mechanized: gqa reduces kv heads so attention communication is smaller than linear-layer communication — the parallelism choice with less traffic scales on commodity networks. Long-context prefill parallelizes almost perfectly without nvlink. Interconnect investments matter less for cp than tp.
