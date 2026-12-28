# Wave: entry 9996 (2026-12-26)

## 9996. 2DSD speculation framework for looped language models exploiting both token and depth axes with block drafting guided by early-loop predictions and overlapping loop execution: geometric mean speedups up to 9.0x greedy and 6.7x sampling over standard autoregressive decoding while preserving greedy outputs and sampling distribution — and gains SUSTAIN at long context lengths, across drafter architectures and hardware platforms, and at loop counts never seen during drafter training. Recurrent depth is an additional speculation axis invisible to token-only drafting: cheap early loops predict later behavior well enough to draft against. Speculation generality — persistence across context lengths, hardware, and unseen configurations — is achievable but must be measured at each axis; most reported speculation speedups are validated only at the configuration the drafter was trained on. The 2-dimensional result suggests the acceptance-collapse fragility documented elsewhere is partly a drafting-axis limitation, not a speculation-in-principle limit. https://arxiv.org/abs/2612.35772

- Grade: A-
- Bucket: memory-hierarchy
