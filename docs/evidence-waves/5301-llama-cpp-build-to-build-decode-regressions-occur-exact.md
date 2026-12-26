# Wave: entry 5301 (2026-12-26)

## 5301. llama cpp decode speed regresses between adjacent builds with identical flags because engine changes alter memory layout and scheduling making engine version a performance variable — upstream issue — https://github.com/unslothai/unsloth/issues/23585

- Grade: B (reproducible user measurement)
- Bucket: serving-evidence. The engine version sensitivity: adjacent builds differ in decode speed making version pinning and testing necessary — documented.
