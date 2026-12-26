# Wave: entry 2939 (2026-12-26)

## 2939. local routing consistency varies across moe models and trades off against load balance: cache sizes approximately twice the active experts balance effectiveness — 20-model analysis — https://proceedings.iclr.cc/paper_files/paper/2026/file/6a7a2238da2b755e6dc1dbe278c60c2a-Paper-Conference.pdf

- Grade: A (peer-reviewed)
- Bucket: serving. Expert-cache sizing guidance quantified: roughly twice the active experts per token. But routing consistency itself is a model architecture property — some models route locally, others scatter — so offloading effectiveness is model-determined before any system tuning. The cache hit rate achievable is bounded by the model's routing entropy, making offloading quality a per-model measurement rather than a system property.
