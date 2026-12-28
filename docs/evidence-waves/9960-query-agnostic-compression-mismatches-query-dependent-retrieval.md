# Wave: entry 9960 (2026-12-26)

## 9960. Query-Conditioned Reconstruction analysis of multi-vector visual document retrieval: compressed page representations are fixed at offline indexing and reused for all future queries, but different queries rely on different semantic aspects of the SAME page — creating a fundamental mismatch between query-agnostic compression and query-dependent retrieval. Compression discards exactly the variance that some future query will need: the information-value of a page feature is query-dependent, so any query-independent compression is lossy in the wrong dimensions for some distribution of queries. Training-free query-conditioned reconstruction preserves compact reconstructable variation at indexing and instantiates query-specific representations at retrieval. Index-time compression decisions are irreversible commitments against unknown future queries — retrieval-system compression should preserve reconstructability rather than fixed representations. https://arxiv.org/abs/2612.39255

- Grade: A-
- Bucket: memory-hierarchy
