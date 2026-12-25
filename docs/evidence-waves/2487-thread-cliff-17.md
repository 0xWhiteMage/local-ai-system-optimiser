# Wave: entry 2487 (2026-12-25)

## 2487. decode throughput collapses 10x when threads increase 16 to 17: abrupt cliff not gradual — scheduling pathology not memory saturation — reproducible upstream report — https://github.com/ggml-org/llama.cpp/issues/20972
- Grade: B+ (reproducible upstream issue with measurements)
- Bucket: cpu-scheduler. The thread-count cliff replicated in current llama.cpp: synchronization breakdown beyond a threshold — memory utilization collapses because threads stop doing productive work. Thread count is not just diminishing returns but active harm beyond system-specific cliffs. Users must measure their exact configuration: the cliff edge is unpredictable.
