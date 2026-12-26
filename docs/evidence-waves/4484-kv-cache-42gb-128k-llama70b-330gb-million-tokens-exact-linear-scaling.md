# Wave: entry 4484 (2026-12-26)

## 4484. kv cache consumes 42gb at 128k context for llama-3-70b and 330gb at 1 million tokens making long-context inference memory-prohibitive by exact arithmetic — analysis — https://arxiv.org/abs/2609.30854

- Grade: A- (analytical + measurement)
- Bucket: serving. The kv memory wall exact: million-token context needs more memory than four h100s making long-context capacity arithmetic not engineering — kv is 330gb at 1m. Arithmetic prohibitive. Compression mandatory.
