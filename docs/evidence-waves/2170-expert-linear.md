# Wave: entry 2170 (2026-12-25)

## 2170. expert placement trades throughput for vram nearly linearly: 153 tok/s at 21.8 gib down to 52 tok/s at 3.5 gib — the offload dial is a continuum not a binary — controlled measurement — https://doi.org/10.1109/icitce70363.2026.11741414
- Grade: A- (controlled measurement)
- Bucket: gpu-inference. The placement-curve shape measured: each expert layer moved to cpu costs throughput proportionally — users can pick their exact memory-speed point on a continuous dial. Practical consequence: partial offload tuning is a measurement exercise per hardware pair, but the relationship is predictably linear, making interpolation meaningful.
