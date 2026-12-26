# Wave: entry 5458 (2026-12-26)

## 5458. radeon 780m prompt processing regressed 10-19 percent from a single shader compiler commit while token generation stayed unchanged making prefill and decode independently fragile — reproducible bisect — https://github.com/ggml-org/llama.cpp/issues/33625

- Grade: B (reproducible bisect)
- Bucket: amd-evidence. The phase independent regression: prefill and decode regress independently making single metric benchmarking insufficient — reproduced.
