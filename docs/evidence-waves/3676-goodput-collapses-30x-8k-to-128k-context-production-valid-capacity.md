# Wave: entry 3676 (2026-12-26)

## 3676. slo-qualified goodput for a 235b model falls from 38.3 at 8k context to 1.3 at 128k while raw throughput overstates deployable capacity by counting work that breaks the latency contract — measurement — https://doi.org/10.18653/2026.emnlp-industry.64

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The context-length capacity collapse quantified: short-context throughput is not a proxy for long-context deployment because goodput falls 30-43x across the context range — capacity planning must be evaluated at the intended context length. Raising concurrency can raise raw throughput 61 percent while violating slos. Production-valid metrics change every conclusion.
