# Wave: entry 5319 (2026-12-26)

## 5319. the cgroup oom counter counts kernel out of memory declarations while oom kill counts actual kills and they diverge making monitoring based on either alone misleading — measurement — https://veldica.com/guides/cgroup-v2-memory-limit-measured

- Grade: B+ (controlled measurement)
- Bucket: cgroup-evidence. The oom counter semantics: memory pressure events outnumber kills making both counters necessary for correct observability — measured.
