# Wave: entry 3311 (2026-12-26)

## 3311. per-token constraint masking costs 36 microseconds in xgrammar versus 427 milliseconds in outlines for the same python dsl grammar: engine implementation dominates all other costs — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/5c20ca4b0b20b0bd2f1d839dc605e70f-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: structured-output. The implementation-quality chasm quantified: same semantics same hardware four orders of magnitude apart — constrained decoding cost is entirely an engineering artifact not a fundamental cost. Xgrammar compiles to 36-191us per token while naive engines recompile automata per step. Engine selection is the whole decision for structured output workloads.
