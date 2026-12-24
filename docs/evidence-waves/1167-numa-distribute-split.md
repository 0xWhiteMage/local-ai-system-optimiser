# Wave: entry 1167 (2026-12-24)

## 1167. numa distribute on dual epyc: prefill doubles but decode stays flat or slightly worse; cache state confounds measurements — llama.cpp discussion 11733 — https://github.com/ggml-org/llama.cpp/discussions/11733
- Grade: B+ (controlled repeated measurements, anomaly investigation documented)
- Bucket: numa. Original dual-socket evidence thread: --numa distribute doubles prompt processing but token generation stays flat or slightly worse than single-socket — and dropping caches between runs changes decode results materially, exposing a measurement-confound most NUMA comparisons miss. The decode/prefill NUMA split documented at the source.
