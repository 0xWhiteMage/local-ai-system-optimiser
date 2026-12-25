# Wave: entry 2474 (2026-12-25)

## 2474. kv cache size for 100k context reaches tens of gb per model instance: memory growth linear in context length quantified across models — benchmark — https://aclanthology.org/2024.findings-emnlp.266.pdf
- Grade: B+ (benchmark)
- Bucket: inference-architecture. The kv memory arithmetic documented: long context multiplies memory per instance — capacity planning for long-context serving is dominated by kv, not weights. Context length is a memory-capacity decision with quantified scaling. Combined with the lost-in-the-middle evidence: paying memory for context the model can't use well.
