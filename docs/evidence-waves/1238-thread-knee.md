# Wave: entry 1238 (2026-12-24)

## 1238. decode thread knee methodology: generation peaks then degrades as memory bandwidth saturates while prefill keeps scaling — arm learning paths — https://learn.arm.com/learning-paths/cross-platform/llm-decode-roofline/threads-and-size/
- Grade: B+ (vendor-curated measurement methodology with example sweeps)
- Bucket: threading. The decode/prefill thread-scaling split demonstrated: prefill scales with threads (compute-bound) while decode peaks early and degrades (bandwidth-saturated) — on the example system tg128 falls from 33.8 t/s at 2 threads to 27.3 at 4 while pp512 nearly doubles. Thread count must be chosen per-phase; a single number cannot serve both.
