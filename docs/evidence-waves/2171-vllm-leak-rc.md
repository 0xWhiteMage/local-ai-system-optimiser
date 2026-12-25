# Wave: entry 2171 (2026-12-25)

## 2171. vllm host memory leak root-caused: recording gated on attention spec type but draining gated on mamba layers — standard models record forever and never drain — gc freeze hides the growth from tracemalloc — engine fix — https://github.com/vllm-project/vllm/pull/44490
- Grade: A- (root-caused engine fix)
- Bucket: serving-config. The leak mechanism documented precisely: one int per allocated block per request, growing linearly forever under sustained load — and invisible to python memory tooling because gc.freeze hides it. The diagnosis lesson generalizes: production memory growth that looks like allocator fragmentation can be plain unfreed lists hidden from the garbage collector. Fixed upstream, but the pattern (record/drain gate mismatch) is a recurring engine bug shape.
