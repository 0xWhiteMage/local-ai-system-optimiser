# Wave: entry 3677 (2026-12-26)

## 3677. buffered io writeback is drained by a single kernel flusher thread per device so when drain falls behind dirty throttling pauses writers with the stalls invisible to iostat and every standard counter — measurement — https://arxiv.org/abs/2609.12597

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The writeback serialization documented: one thread per device creates a hidden bottleneck that standard observability cannot see — cloud oltp databases stall for seconds while monitoring shows nothing. Multi-volume placement halves transaction latency. Kernel io paths have invisible scaling limits.
