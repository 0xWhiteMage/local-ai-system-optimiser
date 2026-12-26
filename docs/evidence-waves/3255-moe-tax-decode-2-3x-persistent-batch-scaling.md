# Wave: entry 3255 (2026-12-26)

## 3255. the moe serving tax reaches 2-3x versus flop-equivalent dense models and persists through batch scaling — worst for decode at production batch sizes — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: moe. The moe tax replicated at production scale with batch-size breakdown: the penalty is structural — expert fragmentation and routing overhead do not amortize away. Sparse models cost substantially more serving resources than their active parameters suggest. Capacity planning on active-parameter counts underestimates moe serving cost 2-3x.
