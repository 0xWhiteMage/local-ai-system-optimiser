# Wave: entry 4761 (2026-12-26)

## 4761. malloc returns null on memory exhaustion only on windows while linux and other unix systems kill processes via oom killer first making allocation failure handling code dead on linux — measurement — https://arxiv.org/abs/2208.08484

- Grade: B+ (controlled measurement, cross-OS)
- Bucket: linux-memory. The allocation-failure illusion: applications cannot handle memory exhaustion gracefully on linux because the kernel kills rather than fails making error paths untestable dead code — null never returned. kill-first design. structural.
