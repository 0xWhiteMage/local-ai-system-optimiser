# Wave: entry 5502 (2026-12-26)

## 5502. numa memory mirroring solves cross node access but provides no real speedup because threads remain bound to a shared threadpool making partial numa fixes ineffective — engine developer measurement — https://github.com/ggml-org/llama.cpp/pull/14969

- Grade: B+ (engine developer measurement)
- Bucket: numa-evidence. The partial numa fix failure: memory placement alone insufficient without thread placement making numa optimization all or nothing — measured. numa complexity hardened.
