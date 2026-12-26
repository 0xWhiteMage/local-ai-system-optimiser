# Wave: entry 5439 (2026-12-26)

## 5439. ollama generation rate stays flat from 4k to 16k context then collapses 32.3 to 5.0 tokens per second at 24k when layers spill to cpu making the context memory cliff binary not gradual — controlled measurement — https://www.bigiron.cc/guides/ollama-default-context-length-tiers-and-surprise-vram-exhaustion

- Grade: B+ (controlled measurement)
- Bucket: serving-evidence. The context cliff shape: decode speed is flat until memory forces partial offload then collapses 6x making capacity planning binary — measured replicated with the memory limit cliff findings.
