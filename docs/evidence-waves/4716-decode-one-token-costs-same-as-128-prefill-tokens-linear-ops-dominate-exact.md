# Wave: entry 4716 (2026-12-26)

## 4716. the linear operation cost for one decode token nearly equals that of 128 prefill tokens because of arithmetic intensity asymmetry making decode 128x less efficient per token in linear layers — measurement — https://www.usenix.org/system/files/osdi24-agrawal.pdf

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: gpu. The decode inefficiency exact at kernel level: one decode token costs as much compute time as 128 prefill tokens because low arithmetic intensity wastes the wide gemm — 128x per-token cost. intensity-determined. batching is the fix.
