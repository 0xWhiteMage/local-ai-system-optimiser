# Wave: entry 3621 (2026-12-26)

## 3621. under continuous batching kv cache size dominates scheduling behavior while prediction errors in job length have minimal impact because continuous admission reduces the influence of scheduling order — measurement — https://hdl.handle.net/10356/214524

- Grade: B (controlled measurement)
- Bucket: serving. The scheduling-irrelevance finding under dynamic batching: memory capacity not scheduling order determines behavior when admission is continuous — scheduler sophistication matters less than cache capacity. Static batching amplifies scheduling while dynamic batching erases it. Capacity planning dominates scheduling optimization under continuous batching.
