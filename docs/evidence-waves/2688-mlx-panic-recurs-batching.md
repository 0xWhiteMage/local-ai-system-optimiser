# Wave: entry 2688 (2026-12-26)

## 2688. mlx kernel panic recurs despite kv-cache mitigation: continuous batching mid-batch admission triggers completememory underflow with prompt-cache-bytes already set — m4 pro 48gb three panics in one day — upstream issue — https://github.com/ml-explore/mlx-lm/issues/1666

- Grade: B (upstream issue, reproduced three times)
- Bucket: apple-memory. The macgpu evidence hardens again: the wired-limit-plus-bounded-cache mitigation closed issue 883 but the panic recurs under continuous batching — concurrent variable-length admission is a second trigger path the memory bound does not cover. Wired memory cannot be reclaimed by macOS at all, so every new trigger path is a kernel-panic path, not a process-failure path. Apple inference memory safety is not solvable inside the engine — the OS-level headroom the macgpu target enforces is the only layer that covers unknown future triggers.
