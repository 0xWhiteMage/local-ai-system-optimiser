# Wave: entry 3270 (2026-12-26)

## 3270. transplanting mmap loading into mlx shows dramatic speedups for some large models but regressions for small models: memory management strategies are framework-design-coupled — measurement — https://atomgradient.github.io/OptMLX/paper.pdf

- Grade: B+ (controlled measurement)
- Bucket: apple-silicon. The technique-transfer failure documented: llama.cpp's winning memory strategies do not transplant into mlx because the frameworks make different lifecycle tradeoffs — techniques cannot be evaluated apart from the memory-model context they serve. Explains why cross-engine technique comparisons mislead: the mechanism is framework-shaped not hardware-shaped.
