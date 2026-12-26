# Wave: entry 5153 (2026-12-26)

## 5153. at concurrency 64 itl p99 explodes from 9.4 to 90.6ms making high concurrency tail-hostile even as throughput keeps rising — measurement — https://ttlab.hopto.org/blog/vllm-features-02-scheduler-measured?lang=en

- Grade: B+ (controlled measurement)
- Bucket: serving-evidence. The tail explosion point: beyond moderate concurrency tail latency degrades 10x making capacity planning tail-driven — measured.
