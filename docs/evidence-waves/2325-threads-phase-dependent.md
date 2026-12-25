# Wave: entry 2325 (2026-12-25)

## 2325. decode thread scaling follows memory bandwidth not core count: intel laptop saturates after few threads, apple m4 scales near physical cores — prefill scales to all threads — measured — https://postprint.net/sources/01a2a836-fd44-7072-a4f1-1ca78188e478
- Grade: B+ (controlled cross-platform measurement)
- Bucket: cpu-inference. The thread-count answer decomposed by phase: decode saturates at bandwidth (system-dependent), prefill keeps scaling with compute. Optimal thread count is phase-dependent — no single setting is right for both. Reinforces tunables-are-operating-point-functions and explains contradictory folk advice about thread counts: both sides measured different phases.
