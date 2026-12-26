# Wave: entry 5906 (2026-12-26)

## 5906. pre registered experiment finds memory mapped model weights are the first reclaim victim under cgroup memory pressure causing 27 second mid run reload stalls even when the server is configured never to evict making mmap residency unreliable exactly when memory matters — pre registered controlled experiment — https://blog.karthikbabu.me/blog/post/llm-perf-06-experiments/

- Grade: B+ (pre-registered controlled experiment)
- Bucket: measurement-evidence. Mmap residency unreliable under pressure: kernel reclaims mapped weights first making mmap the wrong choice exactly when memory is tight — mmap evidence cluster hardened with mechanism.
