# Wave: entry 3384 (2026-12-26)

## 3384. quantizing value cache per-channel significantly worsens accuracy regardless of key treatment while keys need per-channel: the correct kv quantization is asymmetric — measurement — https://proceedings.mlr.press/v235/liu24bz.html

- Grade: A (peer-reviewed measurement)
- Bucket: kv-cache. The kv quantization structure documented: key outliers live in fixed channels while values have no pattern — a single quantization scheme cannot serve both. Explains part of the kv accuracy variance across implementations: the dimension choice matters as much as bitwidth. Mechanistic evidence for why naive fp8-everything fails at long context.
