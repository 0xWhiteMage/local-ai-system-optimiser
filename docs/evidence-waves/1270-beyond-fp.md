# Wave: entry 1270 (2026-12-24)

## 1270. better-than-full-precision kv caches: trained quantization beats native quality by 1.5-2.0 points — Beyond study — https://aclanthology.org/2026.emnlp-main.526.pdf
- Grade: A (peer-reviewed, multi-model evaluation)
- Bucket: kv-quantization. Quantization can IMPROVE model quality: trained KV quantization beats native full-precision by 1.5-2.0 points on aggregate benchmarks because language-model loss selects better discretizations than fp16 rounding. The frame 'quantization = quality loss' is empirically false for trained approaches — quantization is a quality dimension, not just a compression one.
