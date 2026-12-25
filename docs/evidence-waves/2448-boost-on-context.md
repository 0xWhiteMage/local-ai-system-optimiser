# Wave: entry 2448 (2026-12-25)

## 2448. cuda context creation forces maximum boost clocks at zero utilization: power decouples from utilization — a deliberate latency oriented default inverting dvfs expectations — 336k fleet observations plus controlled experiments — https://arxiv.org/abs/2605.23918
- Grade: A- (fleet measurement plus controlled dose-response)
- Bucket: power-management. The boost-on-context mechanism documented with fleet-scale evidence: idle gpus with resident contexts burn maximum clock power indefinitely — h100 bare idle 71.8w but context-resident idle is far higher. Power is a fixed cost once the context exists. Deliberate vendor design for latency: frequency ramps cost microseconds of response time. The consolidation evidence now has vendor-intent context: this is a latency-versus-power tradeoff the vendor chose for you.
