# Wave: entry 3160 (2026-12-26)

## 3160. controlled comparison fixes the kv cache ratios: mha 1x gqa 3x mla 5.6x mqa 12x compression, and at 128k context mha is physically impossible on a 16gb card while mla fits — controlled measurement — https://bryanvine.github.io/mla-gpt/attention-variants.html

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The architecture-capacity coupling quantified cleanly: attention-variant choice is the single largest memory decision in model selection — larger than any system-level optimization. Model selection is memory-capacity selection. Explains the industry shift to mla/gqa: cache width is decoupled from model quality, making compression nearly free at design time but impossible after.
