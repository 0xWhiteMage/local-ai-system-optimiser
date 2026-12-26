# Wave: entry 3004 (2026-12-26)

## 3004. draft-model speculative decoding incurs 10 percent per-token memory overhead versus 1.3-3.1 percent for eagle-style single-layer approaches: method choice determines the capacity tax — measurement — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2025/Archive/EECS-2025-224.pdf

- Grade: B+ (measurement)
- Bucket: serving. Speculation methods differ 3-8x in their memory tax: draft models cost real capacity while self-drafting approaches are nearly free — the speculative decision is also a capacity decision. Method selection interacts with the concurrency inversion: expensive drafts worsen the high-load penalty. The technique family is not one technique.
