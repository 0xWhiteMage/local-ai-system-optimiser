# Wave: entry 5038 (2026-12-26)

## 5038. gb10 decode runs 30b moe at 89 tokens per second versus 32b dense at 10.7 making moe architecture the defining performance characteristic of the bandwidth-bound platform — measurement — https://github.com/DandinPower/llama.cpp_bench/blob/main/dgx_spark/report.md

- Grade: B+ (controlled measurement on target hardware)
- Bucket: gb10. The moe dominance exact: sparse activation delivers 8x dense throughput on bandwidth-bound hardware making model architecture the largest user-controlled performance variable — replicated. model selection.
