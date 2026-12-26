# Wave: entry 3802 (2026-12-26)

## 3802. malloc returns null only on windows under memory pressure: on linux and other unix systems allocation success does not mean the memory exists — measurement — https://arxiv.org/abs/2208.08484

- Grade: A- (peer-reviewed measurement)
- Bucket: oom. The allocation-contract evidence bearing on oom tier: applications cannot detect memory exhaustion through allocation failure because heuristic overcommit lies — defensive programming against oom is impossible at the application level. The kernel promise of memory is unreliable by default design. Oom behavior is structurally surprising to applications.
