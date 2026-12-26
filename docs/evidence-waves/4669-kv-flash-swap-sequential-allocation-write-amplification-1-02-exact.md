# Wave: entry 4669 (2026-12-26)

## 4669. kv cache flash swapping with sequential block allocation achieves write amplification of 1.02 versus random allocation while left-append strategies degrade into random io making allocation policy flash-endurance-critical — measurement — https://proceedings.neurips.cc/paper_files/paper/2025/file/4431224d3762aa655f0aee4eaf04ff16-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement, NeurIPS)
- Bucket: serving. The flash endurance dimension: kv offload to ssd is viable only with sequential allocation since random patterns multiply wear making offload design endurance-constrained — waf 1.02 achievable. random fatal. allocation-critical.
