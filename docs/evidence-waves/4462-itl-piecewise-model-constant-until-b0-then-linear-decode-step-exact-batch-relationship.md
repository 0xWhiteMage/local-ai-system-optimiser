# Wave: entry 4462 (2026-12-26)

## 4462. inter-token latency is constant at minimum until batch size reaches saturation point b0 then grows linearly with each additional request: decode latency is piecewise exact — measurement — https://arxiv.org/html/2610.17689

- Grade: B+ (controlled measurement)
- Bucket: serving. The itl model documented: decode latency is flat then linear making batch size the exact control knob for token latency — latency is piecewise. Batch controls exactly. Saturation point real.
