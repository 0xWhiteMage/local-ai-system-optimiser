# Wave: entry 4332 (2026-12-26)

## 4332. azure production traces show median output lengths of only 8 tokens for code and 41 for conversation against median inputs of 1930 and 928: production serving is overwhelmingly input-dominated — measurement — https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2026.1873627/full

- Grade: A (production trace measurement, Azure)
- Bucket: serving. The input dominance quantified at production scale: outputs are tiny relative to inputs making production llm serving a prefill-and-cache problem — input dominates. Output is minor. Serving is prefill-shaped.
