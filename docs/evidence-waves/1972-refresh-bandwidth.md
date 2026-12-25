# Wave: entry 1972 (2026-12-25)

## 1972. dram refresh inherently costs 8.8 percent of bandwidth and the fraction grows with capacity: refresh operations block reads, and refresh rate doubles above 85c — memory bandwidth is temperature-dependent — dram characterization — https://doi.org/10.1109/access.2021.3084749
- Grade: A- (systematic characterization)
- Bucket: memory-hardware. Memory bandwidth is not a constant: refresh overhead eats nearly 9% at baseline, rises exponentially with device capacity, and doubles when hot. Temperature-dependent bandwidth means thermal state directly modulates decode speed on bandwidth-bound inference — a mechanism-level connection between thermal management and tokens/s that exists even below any throttling threshold. Cooling is a bandwidth intervention, not just a longevity one.
