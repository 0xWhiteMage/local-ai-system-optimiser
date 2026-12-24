# Wave: entry 1403 (2026-12-24)

## 1403. production outputs are shrinking over time: median output length fell below 100 tokens while inputs stay stable — year-long serving evolution — https://arxiv.org/html/2608.13573
- Grade: A- (year-long production trace analysis)
- Bucket: workload. Serving workloads drift: over a production year input lengths stayed stable in the thousands while median output length fell from hundreds to under 100 tokens — the workload is becoming more prompt-heavy, shifting the cost balance toward prefill. Optimization targets age: a system tuned for decode-heavy serving drifts out of tune as usage evolves.
