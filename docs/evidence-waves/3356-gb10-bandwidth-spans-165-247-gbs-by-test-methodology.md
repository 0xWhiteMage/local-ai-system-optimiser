# Wave: entry 3356 (2026-12-26)

## 3356. measured gb10 bandwidth spans 165 to 247 gb/s depending on the test: clpeak reads hit 90 percent of spec but cache-bypassing loads only 61 percent — measurement — https://gpuwerk.com/dgx-spark/guides/dgx-spark-memory-bandwidth-measured/

- Grade: B+ (aggregated controlled measurements)
- Bucket: gb10-hardware. The bandwidth measurement-shape documented: peak-capable access patterns achieve 247 gb/s while realistic cache-bypassing patterns get 165 — a 1.5x spread across methodologies on identical hardware. Decode kernels sit between depending on access shape. Bandwidth specifications are best-case patterns; comparing cross-platform numbers requires matching measurement methods.
