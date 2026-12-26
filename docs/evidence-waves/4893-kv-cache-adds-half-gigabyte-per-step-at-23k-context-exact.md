# Wave: entry 4893 (2026-12-26)

## 4893. at 23k tokens of context a hybrid model adds roughly half a gigabyte to every decode step reads reaching a sixth of weight bytes making kv re-reads first-order in long-context decode cost — measurement — https://pinglin.tw/blog/optimizing-apple-silicon-gpu-for-transformer-inference/

- Grade: B (independent measurement)
- Bucket: apple-silicon. The kv decode tax exact: long context decode cost grows linearly in memory traffic per step making context length a decode-speed variable not just memory-capacity — context costs speed. arithmetic exact.
