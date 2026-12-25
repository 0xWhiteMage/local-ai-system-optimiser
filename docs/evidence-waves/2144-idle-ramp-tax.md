# Wave: entry 2144 (2026-12-25)

## 2144. idle-to-active ramp is a one-time tax per transition: first request after 60s idle costs 147ms extra on h100 and 220ms on a100 — steady state returns by request two — controlled measurement — https://arxiv.org/html/2605.23918v2
- Grade: A- (controlled measurement)
- Bucket: gpu-power. The clock-ramp cost precisely bounded: a single warmup or keep-alive probe eliminates it entirely. The tax is transition-shaped not continuous — so power-saving idle states cost almost nothing if the serving layer probes. Interactive single-user inference pays it constantly (every idle gap); serving with steady traffic never does. Explains why latency feels worse in interactive use than benchmarks suggest.
