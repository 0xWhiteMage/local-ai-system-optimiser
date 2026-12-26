# Wave: entry 3083 (2026-12-26)

## 3083. a measurement-driven optimization campaign took native rocm inference from 0.033x of llama.cpp to decode parity on identical silicon: relentless roofline discipline attributing every millisecond — engineering measurement — https://papers.hanzo.ai/pdfs/hanzo-rocm-inference.pdf

- Grade: B (measurement-driven engineering documentation)
- Bucket: amd-hardware. The software-ceiling demonstration: a 30x improvement from kernel and architectural work on identical hardware proves the initial performance was nearly all software gap. Backend maturity is a larger variable than hardware class for inference — early backend measurements characterize the software, not the silicon. Validates the reproduction-shrinks-gaps pattern: first measurements of immature backends are upper bounds on hardware cost.
