# Wave: entry 4525 (2026-12-26)

## 4525. kv cache memory consumption is architecture-dependent with mistral sliding-window stopping at 511.9mb llama reaching 8gb at 16k context and qwen holding 64k in 3.5gb making capacity model-specific — measurement — https://arxiv.org/abs/2611.37273

- Grade: B+ (controlled measurement)
- Bucket: serving. The kv architecture dependence exact: memory footprint varies 15x across models at same context making capacity planning architecture-specific not generic — kv varies 15x. Architecture determines. No universal.
