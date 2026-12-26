# Wave: entry 4851 (2026-12-26)

## 4851. stock postgresql with default dirty ratios stalls completely for 40-80 seconds during checkpoints because ratio-based dirty limits cache gigabytes on modern ram making percentage defaults dangerous at scale — measurement — https://arxiv.org/abs/1906.09667

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The dirty-ratio scale failure: percentage-based dirty limits grow with ram making the same default increasingly dangerous as memory grows — 80s stalls. scale-broken default. bytes required.
