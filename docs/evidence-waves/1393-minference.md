# Wave: entry 1393 (2026-12-24)

## 1393. prefill quadratic wall quantified: 1m tokens takes 30 minutes on a100 for an 8b model — sparse attention recovers 10x with accuracy maintained — minference — https://proceedings.neurips.cc/paper_files/paper/2024/file/5dfbe6f5671e82c76841ba687a8a9ecb-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: sparse-attention. The long-context prefill wall quantified: 1M tokens = 30 minutes of pure prefill on one A100 for an 8B model. Attention matrices have three exploitable sparse patterns (A-shape, Vertical-Slash, Block-Sparse) that dynamic sparse computation leverages for 10x prefill speedup without fine-tuning or accuracy loss. The quadratic wall is real but the attention matrix's actual information density is low.
