# Wave: entry 4877 (2026-12-26)

## 4877. each block device is drained by a single kernel flusher thread over high-latency shallow-queue paths making writeback the hidden bottleneck in cloud oltp with stalls invisible to iostat — measurement — https://arxiv.org/abs/2609.12597

- Grade: B+ (controlled measurement, cloud OLTP)
- Bucket: linux-io. The flusher serialization: kernel writeback is single-threaded per device creating a structural bottleneck when drain falls behind making dirty throttling stalls inevitable under burst — serialized. invisible stalls. architectural.
