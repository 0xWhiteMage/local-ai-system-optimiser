# Wave: entry 3894 (2026-12-26)

## 3894. the prefill memory-to-compute transition occurs empirically between 150 and 512 tokens across a100 h100 h200 and models 7b-32b: short prompts are memory-bound not compute-bound — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/bbb7506579431a85861a05fff048d3e1-Paper-Conference.pdf

- Grade: A- (mlsys measurement)
- Bucket: serving. The prefill regime boundary measured across hardware generations: prompts under a few hundred tokens do not saturate compute making short-prompt prefill bandwidth-limited like decode — the prefill/decode dichotomy is length-dependent not phase-intrinsic. Serving economics depend on prompt length distribution. Phase classification requires length context.
