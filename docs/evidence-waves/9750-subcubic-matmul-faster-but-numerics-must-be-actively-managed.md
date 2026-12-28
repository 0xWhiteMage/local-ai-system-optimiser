# Wave: entry 9750 (2026-12-26)

## 9750. First integration study of sub-cubic matmul algorithms in LLM training and inference: the algorithmic speedup is real — up to 12% training time over PyTorch FSDP, 28% prefill P90 and 10% decode P90 over vLLM on H200 — but only after adding quantization techniques to reduce the numerical error the sub-cubic algorithm introduces over the cubic algorithm, fusion redesign, and communication-overlap rework; direct integration leaves significant performance on the table. Changing the matmul algorithm changes the arithmetic, not just the speed: numerical correctness is algorithm-dependent, so algorithmic speedups are never drop-in, and realising them requires co-designing the error management. https://arxiv.org/abs/2612.40290

- Grade: B+
- Bucket: correctness-validation
