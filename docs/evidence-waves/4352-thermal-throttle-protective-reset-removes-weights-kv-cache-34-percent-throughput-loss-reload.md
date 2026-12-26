# Wave: entry 4352 (2026-12-26)

## 4352. gpu thermal throttling triggers a protective reset that removes model weights and kv cache forcing full reload causing 34.2 percent throughput loss: thermal events are catastrophic not gradual for inference — measurement — https://wangdan.people.ust.hk/Publication/sigenergy-eir-final164.pdf

- Grade: A- (controlled measurement)
- Bucket: serving. The thermal catastrophe documented: throttling wipes loaded models making thermal events session-destroying not merely slowing — throttling reloads. Recovery is expensive. Prevention is uptime-critical.
