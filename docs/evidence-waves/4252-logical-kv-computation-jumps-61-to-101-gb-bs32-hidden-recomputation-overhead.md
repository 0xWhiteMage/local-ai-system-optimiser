# Wave: entry 4252 (2026-12-26)

## 4252. logical kv computation jumps from 61 gb to 101 gb at batch-32 under memory pressure: memory limits trigger hidden recomputation that increases actual memory traffic beyond theoretical minimum — measurement — https://dl.acm.org/doi/10.1145/3832810.3832894

- Grade: A- (controlled measurement)
- Bucket: serving. The recomputation overhead quantified: memory pressure causes 65 percent extra memory traffic through recomputation making memory-limited serving do more work not less — memory pressure increases traffic. Recomputation is hidden. Static analysis misses it.
