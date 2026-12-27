# Wave: entry 6343 (2026-12-26)

## 6343. upstream kernel analysis finds gqa decode reading the same kv range up to 7 times per step with grouped loading recovering 1.2 to 2.4x decode making decode bandwidth waste implementation dependent not fundamental — upstream kernel analysis — https://github.com/ggml-org/llama.cpp/pull/35128/files

- Grade: A- (upstream kernel analysis)
- Bucket: linux-evidence. Cpu inference evidence: decode bandwidth waste is partly implementation artifact with grouped kv loading recovering multiples of throughput meaning bandwidth ceilings move with kernel quality — cpu evidence.
