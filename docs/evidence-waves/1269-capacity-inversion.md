# Wave: entry 1269 (2026-12-24)

## 1269. capacity-driven prefix retention inverts the kv quantization value equation: avoided re-prefill outweighs decode overhead — UltraQuant — https://aclanthology.org/2026.emnlp-industry.161.pdf
- Grade: A (peer-reviewed industry track, production-derived session replay)
- Bucket: kv-quantization. KV quantization value inverts under concurrency: FP8 KV decodes slightly faster but fills memory earlier — evicting reusable prefixes and forcing expensive re-prefill — while 4-bit KV's 3.2-3.4x capacity keeps prefixes resident, reaching 2.34-3.25x the prefix-hit ratio. Under production multi-turn load, avoided prefill work outweighs decode overhead: KV quantization is a capacity feature first, speed feature second.
