# Wave: entry 4532 (2026-12-26)

## 4532. kv cache end-to-end speedup increases from 1.34x to 8.62x with context length but collapses under memory pressure making cache benefit workload-and-system-dependent — measurement — https://www.mdpi.com/2079-9268/16/4/52

- Grade: B+ (controlled measurement)
- Bucket: serving. The kv benefit variance documented: cache speedup spans 6x range by context and vanishes under pressure making benefit unpredictable — kv speedup varies 6x. Pressure kills. Unpredictable.
