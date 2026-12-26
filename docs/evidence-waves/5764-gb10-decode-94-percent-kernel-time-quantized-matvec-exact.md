# Wave: entry 5764 (2026-12-26)

## 5764. gb10 decode kernel profiling shows quantized matrix vector multiplication accounting for 93.77 percent of summed kernel duration across 1813 kernels per step confirming decode is weight streaming dominated with negligible other work — direct kernel trace measurement — https://github.com/ggml-org/llama.cpp/discussions/16578

- Grade: B+ (controlled measurement)
- Bucket: gb10-evidence. Decode kernel breakdown exact: weight matrix streaming is 94 percent of decode kernel time making memory bandwidth the singular decode lever on gb10 — direct trace evidence.
