# Wave: entry 4020 (2026-12-26)

## 4020. production llm request arrivals are persistently bursty with coefficients of variation above 1 and no single stochastic process fits across workloads: poisson-based benchmarking is structurally unrealistic — measurement — https://www.usenix.org/system/files/nsdi26-xiang-servegen.pdf

- Grade: A+ (nsdi production measurement)
- Bucket: measurement. The arrival process reality quantified at scale: real serving load is bursty in ways poisson generators cannot express meaning benchmark results under synthetic arrivals misestimate production behavior — capacity measured under poisson is capacity for a load that never occurs. Benchmark realism is arrival-shaped. Load generation determines validity.
