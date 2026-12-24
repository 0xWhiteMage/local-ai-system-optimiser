# Wave: entry 1128 (2026-12-24)

## 1128. rx 7900 xtx undervolt silently stops taking effect past -100mv without crashing; output-stability verification methodology — szafranski tuning log — https://github.com/szafranski/rx7900xtx-qwen3.8-27b-tuning
- Grade: B+ (methodical measurement log, raw data published, honest negative results)
- Bucket: undervolt-methodology. Exemplary RDNA3 tuning discipline: the undervolt offset silently stopped applying past -100 mV with no crash — "no crash, same tok/s" validation would have reported false success. Energy per token -7.9% (-13.9% with clock cap) at -2.2% throughput, with perplexity verified bit-identical before/after a 30-minute soak. The output-stability verification methodology is the standard undervolt testing should be held to.
