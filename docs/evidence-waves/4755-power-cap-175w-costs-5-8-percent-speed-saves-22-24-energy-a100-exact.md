# Wave: entry 4755 (2026-12-26)

## 4755. capping a100 gpus at 175w reduces llama 65b inference speed only 5-8 percent while saving 22-24 percent energy across output lengths but stricter 150w caps degrade speed noticeably with diminishing savings — measurement — https://arxiv.org/html/2402.18593

- Grade: A- (peer-reviewed measurement, HPC-scale)
- Bucket: gpu. The cap tradeoff curve quantified: moderate caps are cheap energy wins for large-batch training-style inference but the curve steepens making the correct cap workload-specific — 5-8% cost for 22-24% saving. diminishing returns. cap-shaped.
