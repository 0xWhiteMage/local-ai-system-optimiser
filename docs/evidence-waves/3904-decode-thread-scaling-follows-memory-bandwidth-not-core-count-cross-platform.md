# Wave: entry 3904 (2026-12-26)

## 3904. cpu decode thread scalability follows memory bandwidth not core count: apple m4 scales to near physical cores while intel single-channel saturates after a few threads — measurement — https://postprint.net/sources/01a2a836-fd44-7072-a4f1-1ca78188e478

- Grade: B+ (controlled measurement)
- Bucket: measurement. The cpu-inference thread guidance validated cross-platform: decode scales until bandwidth saturates making optimal thread count platform-memory-specific — intel single-channel saturates early while apple wide memory scales further. Prefill scales with all threads unlike decode. Thread count is a memory-topology decision.
