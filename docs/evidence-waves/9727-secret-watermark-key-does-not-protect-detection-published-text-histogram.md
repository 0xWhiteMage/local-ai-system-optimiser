# Wave: entry 9727 (2026-12-26)

## 9727. Analysis of table-based LLM text watermarking: the secret key is meant to control detection, but each watermark score depends on text only through a public index, so published watermarked text carries a detectable histogram — a keyless detector built from published documents separates watermarked from unwatermarked documents at AUROC 0.973 on new prompts, and widening the seed from 16 to 64 bits does not help. The protection assumption is wrong: secrecy of the key does not protect detectability because the watermark structure is already public in the outputs. Any provider watermark readable by its own detector is readable by anyone with samples. https://arxiv.org/abs/2612.40475

- Grade: A
- Bucket: security-privacy
