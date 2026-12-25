# Wave: entry 2242 (2026-12-25)

## 2242. output embedding prediction costs one classifier pass per token: scheduling information is not free — implementation analysis — https://proceedings.iclr.cc/paper_files/paper/2025/file/9eb8b5ccb0de594a16548f7c058fdadf-Paper-Conference.pdf
- Grade: A (peer-reviewed implementation)
- Bucket: serving-config. The observability-cost shape in serving scheduling: better scheduling decisions require per-token prediction work that itself consumes the resource being scheduled. Every scheduling sophistication pays a throughput tax. Reinforces the project's core position: measure whether the sophistication pays for itself on your workload — no serving optimization is free.
