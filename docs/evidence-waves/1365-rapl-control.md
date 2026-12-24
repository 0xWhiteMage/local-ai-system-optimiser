# Wave: entry 1365 (2026-12-24)

## 1365. rapl control quality measured: accurate and stable but some benchmarks fail to achieve maximum performance at high power limits — quantitative evaluation — http://people.cs.uchicago.edu/~hankhoffmann/FC2015.pdf
- Grade: A (systematic control-system evaluation)
- Bucket: power-capping. RAPL as a control system quantified: good stability/accuracy/settling on standard metrics but efficiency failures — at high power limits some benchmarks don't reach achievable performance because RAPL's DVFS decisions are generic, not workload-aware. Power capping infrastructure is reliable as a limiter but imperfect as an optimizer — corroborating cap-calibration-needs-measurement.
