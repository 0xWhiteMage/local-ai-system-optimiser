# Wave: entry 4046 (2026-12-26)

## 4046. vllm cold start floor decomposes to cuda graph capture 11.5s process start 13.4s and only 8s weight loading: startup is fixed-cost engine initialization not model transfer — measurement — https://www.digitalocean.com/community/conceptual-articles/cold-start-latency-on-serverless-inference

- Grade: B+ (controlled measurement)
- Bucket: serving. The cold start composition quantified: even fully warmed the startup floor is dominated by engine initialization machinery not model weight movement — faster storage cannot fix cold starts because weights are the minority cost. Autoscaling lag is engine-structural. Cold start is initialization-bound.
