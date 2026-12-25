# Wave: entry 2322 (2026-12-25)

## 2322. serialization format dominates inter-service latency: binary formats cut median delay 80-84 percent versus json — measured — https://doi.org/10.23939/acps2024.02.089
- Grade: B+ (controlled measurement)
- Bucket: serving-config. The api-transport cost quantified: serialization format is a large latency variable for service communication — json is expensive at the margins. For local serving the effect is smaller but nonzero: openai-compatible json apis pay a per-token serialization tax. Transport efficiency matters more as token rate rises.
