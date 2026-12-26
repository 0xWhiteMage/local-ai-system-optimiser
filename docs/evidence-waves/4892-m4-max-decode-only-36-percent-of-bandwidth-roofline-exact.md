# Wave: entry 4892 (2026-12-26)

## 4892. measured decode on m4 max achieves only 36 percent of the idealized bandwidth roofline at 60-70 tok versus 180 theoretical with the gap attributed to kv cache reads non-matmul passes and engine overhead — measurement — https://pinglin.tw/blog/optimizing-apple-silicon-gpu-for-transformer-inference/

- Grade: B (reproducible independent measurement, mlx-vlm)
- Bucket: apple-silicon. The apple decode saturation contradiction: careful measurement shows only a third of roofline achieved contradicting earlier bandwidth-saturated-at-85-percent findings making apple decode efficiency unresolved — tension preserved. engine-dependent likely.
