# Wave: entry 2434 (2026-12-25)

## 2434. expert routing locality varies across moe models: cache effectiveness is model architecture dependent — local consistency trades against local load balance — analysis of 20 models — https://proceedings.iclr.cc/paper_files/paper/2026/file/6a7a2238da2b755e6dc1dbe278c60c2a-Paper-Conference.pdf
- Grade: A (iclr peer-reviewed)
- Bucket: inference-architecture. Expert offloading's feasibility is model-dependent: some models route with strong locality, others don't — cache hit rates differ structurally. No universal expert-caching configuration exists even in principle; the model decides. Most models balance cache effectiveness at sizes approximately twice active experts — a sizing heuristic with measured support.
