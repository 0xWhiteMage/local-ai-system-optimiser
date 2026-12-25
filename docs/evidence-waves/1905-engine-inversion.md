# Wave: entry 1905 (2026-12-25)

## 1905. engine operating-point inversion measured on consumer gpu: llama.cpp wins single-user decode and starts in 2.6 seconds; vllm wins 16-user throughput 1360 tok/s but needs 118-137 seconds startup and reserves most of the card — independent controlled benchmark — https://sharvenrane.com/blog/local-llm-engines-rtx-5070-ti
- Grade: A- (controlled same-hardware measurement, published data files)
- Bucket: model-runtime. The engine tradeoff in one table: single-user decode, memory footprint, startup time, and accuracy all favor lightweight engines; sustained concurrency favors vllm by 2x+. Startup cost alone (2.6s vs 118s) decides which engine suits interactive versus service deployment. vllm memory numbers are reservation settings not requirements — benchmark vram comparisons across engines are partly measuring configuration philosophy. No universal engine recommendation is possible.
