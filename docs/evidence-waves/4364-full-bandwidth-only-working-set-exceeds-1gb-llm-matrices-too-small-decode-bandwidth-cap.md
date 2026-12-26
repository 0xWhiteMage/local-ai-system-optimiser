# Wave: entry 4364 (2026-12-26)

## 4364. full memory bandwidth is only achieved when working set exceeds 1gb but typical llm matrices are far smaller making decode bandwidth structurally underutilized independent of kernel quality — measurement — https://arxiv.org/abs/2602.18568

- Grade: A- (controlled measurement, H100)
- Bucket: serving. The bandwidth ceiling mechanism documented: memory systems need large working sets to reach peak bandwidth making decode bandwidth-limited by access size not hardware — matrices too small. Bandwidth unreachable. Architecture mismatch.
