# Wave: entry 5767 (2026-12-26)

## 5767. zen2 cpu inference optimal thread count splits by phase — 24 threads best for prefill versus 20 for decode with both regressing at 32 from smt contention replicating the phase dependent thread count finding across architectures — reproducible measurement — https://github.com/ggml-org/llama.cpp/discussions/29973

- Grade: B (reproducible user measurement)
- Bucket: cpu-evidence. Thread count phase dependency replicated on zen2: prefill wants more threads than decode and smt hurts both making fixed configuration wrong — cross architecture replication.
