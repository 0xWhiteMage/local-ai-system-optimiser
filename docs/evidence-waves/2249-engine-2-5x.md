# Wave: entry 2249 (2026-12-25)

## 2249. goodput varies up to 2.5x across inference engines under identical traces: preferred kv strategy depends on prefix-reuse rate — comparative evaluation — http://pinnaclepubs.com/index.php/JSISI/article/download/1068/1010/3091
- Grade: B+ (comparative evaluation)
- Bucket: serving-config. Engine selection quantified again as a first-order decision: 2.5x goodput spread on identical hardware and workload. And the winning kv strategy is trace-dependent — prefix-reuse rate determines which memory management wins. No engine is universally best; matching engine to workload shape is the decision. Consistent with the ollama-no-batching and engine-gap evidence.
