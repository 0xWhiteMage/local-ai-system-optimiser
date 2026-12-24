# Wave: entry 1271 (2026-12-24)

## 1271. co-located cpu inference degrades up to 49 percent while dram bandwidth stays below peak — stall time not bandwidth exhaustion is the cause — isa-dependent contention study — https://sol.sbc.org.br/index.php/eradrj/article/download/47122/46878
- Grade: A- (controlled ISA-variant comparison, uncore IMC instrumentation)
- Bucket: memory-contention. Co-located inference contention mechanism: throughput degrades up to 49% with DRAM bandwidth NEVER reaching theoretical peak — memory-stall cycles (measured via uncore counters), not bandwidth exhaustion, cause the loss. Once threads exceed physical cores, scheduling overhead jumps 126.7x and P99 latency 6.4x in a single step. The bandwidth-saturation model of contention is measurably wrong: latency effects bind first.
