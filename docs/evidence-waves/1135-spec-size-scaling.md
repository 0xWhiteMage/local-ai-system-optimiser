# Wave: entry 1135 (2026-12-24)

## 1135. speculative decoding pays less on smaller models: proposing overhead ratio 12.5 percent at 70b but 37.5 percent at 8b — MLSys 2026 — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf
- Grade: A (peer-reviewed systematic study on production vLLM)
- Bucket: speculative-decoding. First systematic production-engine study: draft-model SD effectiveness collapses on smaller targets because the draft/target execution-time ratio rises from ~12.5% (70B) to ~37.5% (8B) — even HIGHER acceptance rates produce less benefit on small models. Explains why speculative-decoding defaults invert across hardware and model scales.
