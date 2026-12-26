# Wave: entry 2811 (2026-12-26)

## 2811. arc b580 vulkan inference: khr_coopmat matrix cores work out of the box on mesa anv, decode scales cleanly with model size as bandwidth-bound theory predicts — measurement — https://github.com/ggml-org/llama.cpp/discussions/12570

- Grade: B (operator measurement)
- Bucket: intel-platform. The clean replication of decode physics on a third vendor: tg scales with bytes-per-token exactly as bandwidth theory predicts once matrix cores engage — the bandwidth-decode law holds across nvidia amd apple and now intel silicon. When a platform obeys the clean prediction the software stack is correct; deviations indicate backend problems not physics.
