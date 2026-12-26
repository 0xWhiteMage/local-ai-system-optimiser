# Wave: entry 3351 (2026-12-26)

## 3351. 4-bit quantization incurs accuracy losses up to 59 percent on long-context tasks while 8-bit preserves accuracy within 0.8 percent: degradation is worse for long-input than long-generation — measurement — https://doi.org/10.48448/d6bz-6981

- Grade: A (large-scale evaluation)
- Bucket: quantization. The length-dependent degradation quantified: quantization errors interact with context length — losses grow where the kv evidence predicted. Multilingual setups amplify further. Model-dependent again: qwen 72b robust under nf4 while llama 70b drops 32 percent under the same method. Rigorous per-model-per-length evaluation is mandatory before deployment.
