# Wave: entry 3032 (2026-12-26)

## 3032. production llm arrivals are bursty with no single best-fit stochastic process: gamma fits one workload, weibull another, exponential a third — capacity models assuming poisson are optimistic under burstiness — nsdi measurement — https://www.usenix.org/system/files/nsdi26-xiang-servegen.pdf

- Grade: A (peer-reviewed production measurement)
- Bucket: serving. The queueing-model mismatch documented: poisson assumptions make latency predictions optimistic, increasingly so near saturation — analytical capacity models are structurally wrong for real traffic. Burstiness itself drifts over time within one service. Capacity planning must measure its own arrival process rather than adopt analytic convenience.
