# Wave: entry 2158 (2026-12-25)

## 2158. thread scaling cliffs replicated with variance structure: beyond the sweet spot the region is unstable not gently degraded — variance explodes at 10 threads while 12 threads lands worst-case — controlled sweep — https://workloft.ai/ships/llama-cpp-threads-trap-2026-06-25.html
- Grade: A- (controlled sweep with repetition)
- Bucket: cpu-inference. The thread-count danger zone characterized: performance above the optimum is unpredictable, not merely worse — same configuration varies 2x run to run. The obvious default (all cores) lands on the worst case. Also xeon evidence that optimum is slightly below physical core count. Thread configuration is a measure-and-pin decision with an unstable region to avoid entirely.
