# Wave: entry 2103 (2026-12-25)

## 2103. flash attention auto default is capability-based not performance-based: wrong for prefill on plain f16 kv — sometimes dramatically slower, growing with context — graviton measurement — https://github.com/ggml-org/llama.cpp/issues/26559
- Grade: A- (controlled measurement with t-tests)
- Bucket: cpu-inference. Engine auto-configuration measured wrong: fa wins decode but loses prefill for plain-f16 kv on cpu, and the auto heuristic cannot express the split. The pattern inverts by phase, by hardware, and by kv type simultaneously — a three-dimensional optimum a boolean cannot capture. Replication of kernel-optima-dont-port and fa2-slower-at-batch-1 evidence, now in the engine's own issue tracker.
