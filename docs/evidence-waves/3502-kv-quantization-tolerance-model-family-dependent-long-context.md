# Wave: entry 3502 (2026-12-26)

## 3502. kv8 quantization causes notable degradation on long texts for the llama family while remaining lossless for mistral and degrading vicuna only at kv4: quantization tolerance is a model-family property — measurement — https://proceedings.mlr.press/v235/li24bb.html

- Grade: A- (peer-reviewed measurement)
- Bucket: quantization. The model-family quantization variance documented: the same bit width is lossless on one architecture and harmful on another at long context — quantization recommendations cannot transfer across model families. Validates per-model empirical verification as the only reliable path. The kv-cache sensitivity ranking inverts between short and long contexts.
