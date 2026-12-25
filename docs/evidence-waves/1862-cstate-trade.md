# Wave: entry 1862 (2026-12-25)

## 1862. core c-states save up to 80 percent of idle processor power but package c-states add exit latency — the transition AND cold-start latency both tax latency-critical work — server sleep state measurement — https://doi.org/10.1109/cloudnet59005.2023.10490055
- Grade: A- (systematic measurement)
- Bucket: cpu-power. The c-state trade quantified: the savings are real and large at idle, but latency-critical services pay twice — transition latency to exit the state plus cold-start latency from flushed microarchitectural state. Agile redesigns recover most savings at 2% cost, but stock hardware offers the binary. For inference servers with bursty interactive load, deep c-states are a tail-latency tax; for batch-oriented or idle-heavy machines they are free energy. No universal answer — again.
