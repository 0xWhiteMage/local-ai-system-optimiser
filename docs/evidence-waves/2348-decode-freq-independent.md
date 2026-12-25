# Wave: entry 2348 (2026-12-25)

## 2348. decode latency unaffected by frequency above 400-600mhz: memory operations take fixed real time — cycles increase but latency constant — measurement — https://arxiv.org/html/2512.22066v1
- Grade: A- (measurement with mechanism)
- Bucket: gpu-inference. The frequency-independence of decode explained mechanistically: memory latency is wall-clock fixed — faster clocks just mean more stall cycles spanning the same memory wait. Quantifies exactly why decode doesn't benefit from compute clocks above a low threshold. Frequency tuning for decode is about energy and thermals only, never speed — direct mechanism support for the ceiling evidence.
