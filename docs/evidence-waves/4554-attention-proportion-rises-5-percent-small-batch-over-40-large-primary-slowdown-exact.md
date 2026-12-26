# Wave: entry 4554 (2026-12-26)

## 4554. attention kernel proportion of decode execution time rises from approximately 5 percent at small batch sizes to over 40 percent at large batches making it the primary contributor to slowdown — measurement — https://arxiv.org/abs/2503.08311

- Grade: B+ (controlled measurement)
- Bucket: serving. The attention dominance scaling exact: attention grows from minor to dominant with batch making large-batch serving attention-bandwidth-limited — attention grows 5 to 40 percent. Batch determines. Bandwidth-limited.
