# Wave: entry 3443 (2026-12-26)

## 3443. serving the same 8b model draws 36 watts on qualcomm inference accelerators versus 1246 watts across four a100 gpus: hardware selection is a 30x energy decision — measurement — https://arxiv.org/abs/2507.00418

- Grade: B+ (controlled measurement)
- Bucket: serving. The serving power spread quantified: gpu count and accelerator class dominate inference energy far beyond any tuning — nemotron-70b spans 148w to 2983w by configuration. Platform choice precedes optimization. For energy-constrained deployments hardware selection is the decision everything else modifies.
