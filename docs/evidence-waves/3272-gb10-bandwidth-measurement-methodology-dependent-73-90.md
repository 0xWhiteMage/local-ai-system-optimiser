# Wave: entry 3272 (2026-12-26)

## 3272. gb10 memory bandwidth measures 73-90 percent of the 273 spec depending on the test: stream triad 200-213, clpeak read 247, single cpu core only 38 gb/s — measurement — https://gpuwerk.com/dgx-spark/guides/dgx-spark-memory-bandwidth-measured/

- Grade: B (controlled multi-unit measurement)
- Bucket: gb10-hardware. The bandwidth methodology sensitivity mapped across five units and six tools: the spec number is achievable only for specific access patterns — stream triad, the most decode-representative pattern, sits at the bottom of the range. One cpu core extracts only 14 percent of peak: per-core parallelism bounds any cpu-side memory access. Decode bandwidth expectations must use pattern-matched measurements.
