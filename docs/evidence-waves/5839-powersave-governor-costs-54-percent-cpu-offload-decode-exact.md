# Wave: entry 5839 (2026-12-26)

## 5839. the powersave governor costs 54 percent decode speed on cpu offloaded inference running the cpu at minimum clock while serving experts with a single governor change recovering throughput from 9.3 to 14.3 tokens per second resolving the governor flatness tension by workload type — controlled paired measurement — https://blog.cuttle.af/laptop-gpu-offload/

- Grade: B+ (controlled paired measurement)
- Bucket: cpugov-evidence. Governor positive evidence with resolution: powersave costs half the decode speed when cpu computes experts but nothing when gpu does the work explaining earlier flat results — governor value workload dependent not universal.
