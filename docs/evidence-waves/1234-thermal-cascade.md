# Wave: entry 1234 (2026-12-24)

## 1234. thermal throttling cascade: watchdog timeout forces driver reset that wipes weights and kv cache — 34.2 percent throughput loss at high ambient — thermal-aware scheduler study — https://wangdan.people.ust.hk/Publication/sigenergy-eir-final164.pdf
- Grade: A (peer-reviewed, 10-hour runs per ambient setpoint, five temperatures)
- Bucket: thermal. Thermal throttling is a cascade, not a slowdown: throttle probability rises 1.5% at 28C to 15.3% at 41C ambient, and once triggered the clock reduction breaches the CUDA watchdog timeout — forcing a driver reset that WIPES model weights and KV cache, requiring full reload. Total throughput impact: 34.2%. Ambient temperature is a binary throughput variable on air-cooled inference, not a smooth one.
