# Wave: entry 6011 (2026-12-26)

## 6011. upstream merge adds direct io model loading avoiding the second full size copy of each tensor making the double memory footprint pathology fixed at the engine level for eager loading — upstream merge documentation — https://github.com/ggml-org/llama.cpp/pull/29749

- Grade: A- (upstream merge documentation)
- Bucket: measurement-evidence. Loading memory pathology fixed upstream: direct io merge eliminates the transient double copy making eager loading memory exact — model loading evidence.
