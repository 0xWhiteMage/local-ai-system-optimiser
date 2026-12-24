# Wave: entry 1189 (2026-12-24)

## 1189. uncore frequency detuning: 2200 to 1500 mhz costs 5 percent tps but saves 12w; 1100 saves 32w — netsoft telco-edge llm study — https://doi.org/10.1109/netsoft70012.2026.11603473
- Grade: A (peer-reviewed, deterministic frequency control, multi-instance measurement)
- Bucket: frequency-efficiency. Uncore (LLC/memory/IO fabric) frequency is a controllable efficiency lever for CPU inference: 2200→1500 MHz costs 6.78→6.45 tok/s (-5%) but saves 12W; 1100 MHz saves 32W at 5.74 tok/s — still above interactive minimums. Memory-bound inference barely needs fast cores but does need uncore bandwidth — yet the uncore itself can be detuned substantially before TPS degrades proportionally.
