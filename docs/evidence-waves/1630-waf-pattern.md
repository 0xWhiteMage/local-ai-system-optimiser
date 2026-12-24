# Wave: entry 1630 (2026-12-24)

## 1630. swap write patterns determine flash wear: sequential kv block allocation achieves write amplification 1.02 versus the 1.40 spec baseline — hifc measurement — https://proceedings.neurips.cc/paper_files/paper/2025/file/4431224d3762aa655f0aee4eaf04ff16-Paper-Conference.pdf
- Grade: A (peer-reviewed NeurIPS)
- Bucket: storage. Write amplification is allocation-pattern-dependent: sequential KV block allocation measures WAF 1.02 — 27% below the SSD's own specification baseline — while scattered allocation amplifies wear. Flash lifetime under inference offload is a software-design variable: how the offload engine writes matters as much as how much.
