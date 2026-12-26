# Wave: entry 3018 (2026-12-26)

## 3018. lane-strided block iteration lifted matvec from 103.5 to 245.8 gb/s — 45 to 97 percent of peak — a 2.37x decode gain from pure kernel shape on identical hardware — measurement campaign — https://papers.hanzo.ai/pdfs/hanzo-rocm-inference.pdf

- Grade: B+ (measurement campaign)
- Bucket: amd. The kernel-shape dominance quantified in production: memory-wall kernels achieve half or near-peak bandwidth purely through access geometry — decode speed differences across engines are mostly memory-shape differences not hardware differences. Replicates the strix shape evidence: bandwidth is a kernel property. Engineering effort on memory shape outperforms any system tuning.
