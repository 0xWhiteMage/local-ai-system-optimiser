# Wave: entry 4255 (2026-12-26)

## 4255. vllm gpu memory utilization is a budget for weights plus activations plus non-torch plus kv cache combined not a simple kv cache fraction: memory accounting is more complex than users assume — measurement — https://supercharleszhu.github.io/posts/2026-06-04-00/

- Grade: B+ (technical analysis)
- Bucket: serving. The memory budget complexity documented: gpu memory utilization covers four different memory categories making simple kv cache calculations wrong — memory accounting is complex. Non-torch memory is invisible. Budgets are misunderstood.
