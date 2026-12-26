# Wave: entry 3290 (2026-12-26)

## 3290. mlx serves one request per process with no built-in scheduler or batching: concurrency requires multiple processes behind a load balancer with no shared kv cache — measurement — https://arxiv.org/abs/2511.05502

- Grade: B+ (peer-reviewed measurement)
- Bucket: apple-silicon. The apple serving stack structural limitation documented: mlx is a single-stream engine — multi-user apple serving pays full per-process memory and forfeits cache reuse across sessions. Engine selection on apple is currently a throughput-versus-concurrency tradeoff with no continuous-batching option. Mlc-llm is stronger for batching while mlx wins single-stream efficiency.
