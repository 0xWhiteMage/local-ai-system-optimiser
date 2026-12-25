# Wave: entry 2625 (2026-12-25)

## 2625. strix halo 256k context inference measured across five engines: prefill 1400-2000 tok/s, decode 40-90, engine selection drives 50 percent variance on identical hardware — operator measurement — https://www.tgbyte.de/blog/en/five-llm-engines-on-strix-halo/
- Grade: B+ (operator measurement)
- Bucket: hardware. Real world target adjacent measurement: 100gb weights in 125gb memory leaves gigabytes of margin — memory configuration determines feasibility of the entire workload class. Engine efficiency variance measured at long context on unified memory. Decode bandwidth ceiling visible: 256 gb/s hardware delivers 40-90 tok/s depending on engine — the bandwidth to tokens conversion is engine quality.
