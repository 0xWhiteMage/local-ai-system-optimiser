# Wave: entry 1126 (2026-12-24)

## 1126. ollama direct-io loader regression: cold load 20s to 50s across versions on dgx spark — issue 20219 — https://github.com/ollama/ollama/issues/20219
- Grade: B+ (detailed version-by-version timing log, same hardware, kernel and driver controlled)
- Bucket: engine-versions. Documented cold-load regression on DGX Spark: qwen3.5:122b load time drifted 20s (0.40.16) to 50s (0.40.21) at the same ~75 GiB direct-IO read — disk bandwidth exonerated (5.2 GB/s dd). Engine version is a first-order operational variable even for model loading, and only the reporter's timing history caught it.
