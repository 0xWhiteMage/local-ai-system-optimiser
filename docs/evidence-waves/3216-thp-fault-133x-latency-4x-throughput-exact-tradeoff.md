# Wave: entry 3216 (2026-12-26)

## 3216. the thp tradeoff in exact numbers: 465 microsecond average fault latency versus 3.5 for base pages — 133x worse per fault — while delivering 4x throughput on streaming workloads — measurement — https://apanwariisc.github.io/publications/asplos-2019-hawkeye/hawkeye-asplos19.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The thp exchange rate quantified precisely: massive per-fault latency cost amortized across 500x fewer faults — the trade is favorable exactly when memory access is streaming and unfavorable when access is sparse or latency-critical. Explains the contradictory thp evidence definitively: both sides measured real but different workload shapes. Thp experimental tier completely validated.
