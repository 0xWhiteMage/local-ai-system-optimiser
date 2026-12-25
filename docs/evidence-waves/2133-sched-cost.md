# Wave: entry 2133 (2026-12-25)

## 2133. io schedulers cost 4-20 percent latency on ultra-low-latency nvme: bfq worst at 19.9 percent read — none wins baseline latency on modern storage — hotstorage measurement — https://www.hotstorage.org/2023/papers/hotstorage23-final1.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: storage-io. The scheduler overhead quantified directly: as device latency falls, software scheduling cost becomes the larger share — bfq adds a fifth to every request. All schedulers hurt throughput versus none (bfq 0.43-0.63x). On fast nvme the default mq-deadline costs 6-7 percent latency for scheduling value that matters only under contention. Scheduler choice is a real but modest latency variable on modern storage.
