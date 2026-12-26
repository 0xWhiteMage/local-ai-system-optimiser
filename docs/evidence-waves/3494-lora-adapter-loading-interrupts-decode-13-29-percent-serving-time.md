# Wave: entry 3494 (2026-12-26)

## 3494. adapter on-demand loading interrupts in-flight decoding consuming 13-29 percent of total request serving time scaling with load: multi-lora serving pays a decode-interruption tax invisible in single-adapter benchmarks — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/atc25-li-suyi-toppings.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: engines. The adapter-serving externality quantified: each new lora load stalls every in-flight decode — the tax is collective not per-request and grows with both adapter count and load. Median interruptions per request rise 4 to 25 across a 3x load increase. Multi-tenant serving capacity depends on adapter locality not just memory.
