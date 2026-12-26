# Wave: entry 3863 (2026-12-26)

## 3863. ttft rises from 2.9s to 42-55s when concurrency caps are reached regardless of prompt size: batch slot exhaustion completely decouples latency from input length making it purely scheduling-determined — measurement — https://doi.org/10.1145/3857383

- Grade: B+ (controlled measurement)
- Bucket: serving. The ttft regime-switch documented: at low concurrency input length dominates latency but at capacity the scheduler ceiling makes prompt size irrelevant — latency behavior is bimodal across the saturation boundary. Serving latency is regime-dependent not monotonic. Prompt optimization is irrelevant in saturated operation.
