# Wave: entry 5435 (2026-12-26)

## 5435. mla attention kv cache cannot shard across tensor parallel ranks because the latent vector is shared making tp duplicate rather than divide kv and requiring data parallel attention — engine documentation — https://gpusmith.com/articles/en/gqa-mla-attention-kv-cache-size-by-architecture

- Grade: B+ (engine documentation)
- Bucket: kv-evidence. The mla parallelism trap: tensor parallelism wastes memory on mla models making parallelism strategy architecture dependent — documented.
