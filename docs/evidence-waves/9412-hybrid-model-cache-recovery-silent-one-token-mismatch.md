# Wave: entry 9412 (2026-12-26)

## 9412. Hybrid-model cache correctness hazard: external cache transfers can report success while the model resumes from an inconsistent state — a complete-hit recovery restored state for the full prompt while the scheduler credited one fewer token, corrupting 2/36 generations silently; cache hit reporting is not recovery correctness, and hybrid linear-attention models need strict-prefix alignment validation. https://arxiv.org/abs/2609.15030

- Grade: A-
- Bucket: correctness
