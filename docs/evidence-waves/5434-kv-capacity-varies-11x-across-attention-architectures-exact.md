# Wave: entry 5434 (2026-12-26)

## 5434. kv cache capacity for 128k sequences varies from 1 to 11 concurrent sequences per 100 gib across attention architectures because per token kv ranges 512 kib mha to 68.6 kib mla making architecture the capacity determinant — arithmetic analysis — https://gpusmith.com/articles/en/gqa-mla-attention-kv-cache-size-by-architecture

- Grade: B+ (arithmetic analysis from model configs)
- Bucket: kv-evidence. The architecture capacity spread exact: attention design determines long context feasibility making model selection a memory decision — documented.
