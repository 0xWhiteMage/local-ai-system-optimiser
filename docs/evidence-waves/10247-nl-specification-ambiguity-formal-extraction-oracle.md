# Wave: entry 10247 (2026-12-26)

## 10247. Specification-driven development analysis: natural-language specifications introduce ambiguity that challenges correctness assurance even as LLMs generate code from intent. Neuro-symbolic extraction breaks specification synthesis into manageable units in a domain-specific language — formal oracles derived from the same natural language the code is derived from. The measurement problem is upstream of generation: when the specification itself is ambiguous, correctness of generated code is undefined — there is no fact of the matter about whether the output is right. Formalizing intent before generation converts vibe-checking into verification, but the extraction step is itself a semantic compression that must be validated against user intent. Matches the specification-effect evidence (9974): one sentence of specification changed behavior by 47-68 points — specification is the highest-leverage surface in the whole pipeline, and investment in specification quality dominates investment in generation quality. https://arxiv.org/abs/2612.40337

- Grade: B+
- Bucket: correctness-validation
