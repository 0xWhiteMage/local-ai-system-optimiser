# Wave: entry 1385 (2026-12-24)

## 1385. ratio-based dirty limits scale with memory and produce writeback bursts: 128gb host idle 36s then flushed 10-12gb in 4-5s repeatedly — production measurement — https://iggy.apache.org/docs/server/linux-tuning/
- Grade: B+ (controlled production measurement)
- Bucket: writeback. Why percentage writeback limits fail on big-memory hosts: at dirty_background_ratio=10 a 128GB host wrote NOTHING for 36 seconds then flushed 10-12GB in 4-5 second bursts — periodic disk saturation delaying unrelated fsyncs. Byte-based limits (256MB background) kept pace smoothly. Ratio semantics scale the wrong way as memory grows: the same percentage means 100x more backlog on a modern host than when the default was chosen.
