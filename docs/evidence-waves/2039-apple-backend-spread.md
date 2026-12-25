# Wave: entry 2039 (2026-12-25)

## 2039. backend engine choice worth 2.8x decode throughput on identical apple hardware — format transition within one vendor worth 2.4x — exceeds any quantization or caching optimization — eight-backend measurement — https://hiesch.eu/beyond-tokens-per-second.pdf
- Grade: A- (controlled cross-backend measurement)
- Bucket: serving-config. Another replication of engine-dominance, now on apple silicon with eight backends: 37 to 105.9 tok/s for the same model on the same machine. Also quantifies the framework-transition effect (ollama's gguf-to-mlx migration alone worth 2.4x) — larger than any os tuning in the entire ledger. Also notable: rss spread from 454mb to 30.4gb across backends for the same model — memory efficiency is engine-design-dominated too.
