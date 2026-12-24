# Wave: entry 1607 (2026-12-24)

## 1607. inference framework throughput differs 11.5x on identical apple hardware: mlx 230 versus pytorch mps 20 tokens per second — production-grade comparison — https://arxiv.org/abs/2511.05502
- Grade: B+ (systematic comparison)
- Bucket: serving-engines. Another independent replication of engine dominance: on the same M2 Ultra, framework choice alone spreads throughput over an order of magnitude (MLX 230, MLC 190, llama.cpp 150, Ollama 35, PyTorch MPS 20 tok/s). MLX saturates GPU above 90% with CPU under 3%. The largest single performance variable on Apple Silicon is the engine, again validating OS-level scope discipline.
