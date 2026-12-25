# Wave: entry 2344 (2026-12-25)

## 2344. redis vendor still mandates thp disabled: fork copy-on-write amplifies with huge pages — whole process memory copies after few event loops — vendor documentation — https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/
- Grade: A (vendor documentation with mechanism)
- Bucket: memory-management. The redis-thp mechanism documented at source: it's specifically the fork-for-persistence pattern that hugepages destroy — copy-on-write granularity jumps from 4k to 2m. Thp harm is workload-mechanism-specific not universal: applications that fork for cow-dependent features suffer structurally. Inference doesn't fork this way — so vendor database guidance doesn't transfer. Evidence for mechanism-specific not universal tuning.
