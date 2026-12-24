# Wave: entry 1348 (2026-12-24)

## 1348. model-load time decides which machine wins: short jobs belong on fast-link machines, long jobs on fast-compute — crossover measured at 20000 tokens — scheduling analysis — https://ariaki.me/en/blog/model-load-time-pcie-paper-vs-measured
- Grade: B (measured analysis with explicit crossover computation)
- Bucket: serving-economics. Load-amortization economics measured: with model loading counted, the same inference job belongs on different hardware depending on output length (crossover ~20K tokens) — fast-link-slow-compute beats slow-link-fast-compute for short jobs and vice versa. Time-to-first-token includes load time, making PCIe topology a serving-economics variable for multi-model or cold-start workloads.
