# Wave: entry 5630 (2026-12-26)

## 5630. measured cold start ranges 51 seconds to 28 minutes across 18 model engine combinations with multi gpu models taking 447 to 1700 seconds versus 51 to 476 single gpu and engine choice shifting startup up to 4x making scale to zero practical only for small single gpu models — controlled measurement — https://modelperf.ai/articles/llm-cold-start-times-nvidia-b300

- Grade: B+ (controlled measurement)
- Bucket: engine-evidence. The cold start wall exact: multi gpu serving cannot autoscale responsively because startup is tens of minutes making capacity planning static not elastic — measured.
