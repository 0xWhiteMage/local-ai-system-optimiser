# Wave: entry 3752 (2026-12-26)

## 3752. over 90 percent of llm cold start is spent outside weight loading: compilation 24.4s engine initialization 17.2s kv profiling 12.6s versus loading 6.9s of a 74.3s total — measurement — https://arxiv.org/abs/2611.16180

- Grade: B+ (controlled measurement)
- Bucket: serving. The cold-start composition documented: faster storage cannot fix cold starts because weights are a small fraction — compilation and initialization dominate so startup optimization must target the engine not the transfer. Autoscaling lag is structural not i-o-bound. Cold start is a compute problem wearing a storage costume.
