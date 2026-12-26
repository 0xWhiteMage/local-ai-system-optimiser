# Wave: entry 2785 (2026-12-26)

## 2785. intel amx bf16 kernels give 3.1-4.4x prefill over existing paths on sapphire rapids single-thread: the kernel wins only above a token-count threshold — controlled measurement — https://github.com/ikawrakow/ik_llama.cpp/discussions/2028

- Grade: B+ (controlled measurement)
- Bucket: cpu-inference. Hardware matrix extensions are a multiple-x cpu prefill lever — but the win materializes only past a small-request threshold, and only for bf16-compatible dataflows. Cpu inference capability is ISA-generation-dependent: the same software gets 4x faster when the silicon feature exists and the kernel uses it.
