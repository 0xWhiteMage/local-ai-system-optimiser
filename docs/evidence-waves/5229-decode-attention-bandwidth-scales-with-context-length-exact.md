# Wave: entry 5229 (2026-12-26)

## 5229. achieved decode attention bandwidth scales from 0.68 tb per second at 4k context to over 5.4 at 128k because longer context enables more parallelism making bandwidth utilization context dependent — measurement — https://servingstudio.cs.washington.edu/blog/attention-variants/assets/interactive/data/decode_bandwidth_grid.md

- Grade: A- (controlled measurement)
- Bucket: serving-evidence. The bandwidth utilization curve: decode bandwidth efficiency rises with context making short context decode the worst case — measured.
