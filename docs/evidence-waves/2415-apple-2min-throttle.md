# Wave: entry 2415 (2026-12-25)

## 2415. macos thermally caps apple gpu roughly two minutes into sustained inference: stock fans leave 27-79 percent of runs throttled, late prompts lose 15-18 percent prefill — measured with telemetry — https://github.com/LazyLocalLLM/glm53-m5-ultra
- Grade: B+ (operator measurement with continuous telemetry)
- Bucket: apple-silicon. The apple thermal ceiling quantified: sustained inference hits the thermal cap in about two minutes under stock fan curves — benchmarks shorter than that measure peak, not production. Sustained-loss range 15-18 percent prefill. Fan control is prohibited in the project, but the evidence matters for user-facing expectations: sustained throughput is a thermal number on apple, not a compute number.
