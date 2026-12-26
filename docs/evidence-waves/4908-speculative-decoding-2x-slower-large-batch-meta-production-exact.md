# Wave: entry 4908 (2026-12-26)

## 4908. speculative decoding can be over twice as slow as non-speculative decoding at large prompts and batch sizes despite generating three tokens per pass making speculation harmful under load — production measurement — https://arxiv.org/abs/2404.19124

- Grade: A- (production measurement, Meta)
- Bucket: serving-evidence. The speculation inversion production-confirmed: speculation is a batch-1-only optimization that actively harms loaded serving making it single-user-relevant only — inversion validated. batch kills it.
