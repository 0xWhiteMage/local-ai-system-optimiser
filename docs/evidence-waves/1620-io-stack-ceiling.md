# Wave: entry 1620 (2026-12-24)

## 1620. for ultra-low-latency nvme the scheduler question itself is open: kernel-bypass spdk reaches 5.9m iops where the linux stack reaches 3.4m — hotstorage analysis — https://www.hotstorage.org/2023/papers/hotstorage23-final1.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: storage. The kernel IO stack itself is the ceiling for ultra-low-latency devices: 3.4M versus 5.9M IOPS kernel-versus-bypass. For inference-relevant IO (model loading, KV offload), the scheduler matters less than the stack — and most inference IO patterns are large sequential reads where scheduler differences mostly vanish. Another domain where folk tuning (scheduler comparisons) optimizes the wrong variable.
