# Wave: entry 1094 (2026-12-24)

## 1094. schedutil frequency hunting on bursty inference: utilization estimate lags, clocks oscillate 29-100 percent — dev.to on-device debugging — https://dev.to/pingredsai/on-device-inference-debugging-part-2-threads-on-big-cores-cpu-at-full-clock-still-slow-6hm
- Grade: B (documented debugging investigation with frequency traces)
- Bucket: governor-mechanism. LLM inference is bursty small work units; schedutil's utilization estimate lags and the frequency oscillates wildly (710-2419MHz swings) even with thermals cool — the mechanism behind governor sensitivity is ramp latency on bursty load, not steady-state behaviour.
