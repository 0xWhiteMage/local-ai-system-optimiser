# Wave: entry 2122 (2026-12-25)

## 2122. kv zero-fill at allocation commits pages immediately on cpu servers: context 4k to 16k adds 86030 page commits — capacity is consumed before use — source-verified measurement — https://arxiv.org/html/2612.02487
- Grade: A- (source-verified measurement)
- Bucket: memory-management. The cache-allocation cost hidden in cpu serving: zero-filling isn't free initialization, it's eager page commitment — configured context size consumes real memory whether or not tokens ever fill it. Ollama and derivatives inherit the behavior; openvino grows on demand instead. Capacity planning on configured context rather than actual usage overcommits memory severely on cpu inference hosts.
