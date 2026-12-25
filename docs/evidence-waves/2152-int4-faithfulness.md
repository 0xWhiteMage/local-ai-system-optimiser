# Wave: entry 2152 (2026-12-25)

## 2152. int4 kv cache degrades faithfulness even when answers stay correct: over 90 percent of faithfulness flips are negative — accuracy metrics miss the degradation — acl audit — https://aclanthology.org/2026.groundlm-1.38/
- Grade: A (peer-reviewed audit)
- Bucket: quantization. The kv-quantization evaluation gap formalized: models keep producing correct strings while losing grounding in evidence — standard accuracy validation certifies degraded systems. Int4's blast radius is worse than measured because the metrics measure the wrong thing. Int8 confirmed nearly lossless across both dimensions, sharpening the int8-safe int4-risky line.
