# Wave: entry 2416 (2026-12-25)

## 2416. apple sustained inference throughput drops 7-18 percent depending on chassis: laptop chassis throttles nearly twice as much as mini — mlx loses slightly more than llama.cpp under sustained load — four-hour measurement — https://contracollective.com/blog/apple-silicon-sustained-throughput-thermal-throttling-m4-m5-pro-m5-max-2026
- Grade: B+ (controlled operator measurement, four-hour runs)
- Bucket: apple-silicon. The chassis dependence of sustained inference measured across three machines: the same silicon delivers different production throughput depending on cooling. Marketing benchmarks measure the first thirty seconds; production runs for hours. Also runtime-dependent: mlx degrades slightly more than llama.cpp sustained — engine choice interacts with thermals. Evidence that sustained numbers, not peak numbers, are the capacity-planning input.
