# Wave: entry 9956 (2026-12-26)

## 9956. Source-of-uncertainty analysis across 16,224 labeled prompts from seven corpora: in autoregressive generation only the next-token distribution conditioned on an already-set prefix is observable during a single generation, so whether uncertainty stems from many valid answers or missing knowledge only becomes visible across REPEATED generations — the appropriate response (clarify versus retrieve versus abstain) cannot be read from one sample. Diffusion LLMs generating distributions over all positions at every denoising step expose the uncertainty source within a single generation. Single-generation uncertainty measurement is construct-limited by the architecture: the autoregressive forward pass hides the ambiguity-versus-ignorance distinction that response selection requires, so uncertainty-aware systems built on single-pass AR outputs are measuring the wrong thing. Measurement instrument determines what can be detected — the diffusion trace is a strictly richer uncertainty instrument. https://arxiv.org/abs/2612.40478

- Grade: A-
- Bucket: measurement-validity
