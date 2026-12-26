# Wave: entry 4812 (2026-12-26)

## 4812. ttft decomposes exactly as queueing plus prefill plus first-token latency enabling quantile-aware routing that targets the dominant component per request — measurement — https://aclanthology.org/2026.findings-acl.1888.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The ttft decomposition actionable: since queueing prefill and decode-start are separable per-request routing can attack whichever dominates — component-targeted. decomposition useful. routing-shaped.
