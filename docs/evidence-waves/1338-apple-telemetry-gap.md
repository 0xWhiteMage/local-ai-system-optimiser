# Wave: entry 1338 (2026-12-24)

## 1338. apple power telemetry gaps measured: gpu rail 42w at full residency while cpu and ane rails read zero on current macos — measurement-infrastructure finding — https://arxiv.org/abs/2606.12765
- Grade: B+ (reverse-engineering measurement, beta macOS caveat noted)
- Bucket: apple-measurement. Apple power telemetry is incomplete: under sustained GPU load the GPU rail reads correctly (~42W at 100% residency) but CPU and ANE power can read zero on current macOS — powermetrics-based energy accounting undercounts total inference cost. Package-vs-wall measurement boundary corroborated with mechanism detail.
