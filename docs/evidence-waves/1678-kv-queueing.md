# Wave: entry 1678 (2026-12-24)

## 1678. llm serving stability is memory-coupled queueing: the processing rate depends on kv cache capacity and the joint input-output distribution because memory per request grows during generation — queueing analysis — https://proceedings.mlr.press/v306/nie26a.html
- Grade: A (peer-reviewed exact analysis)
- Bucket: serving-capacity. Serving capacity is not a fixed number: as requests generate output, memory usage grows linearly, so the simultaneously servable batch shrinks over time. The stability condition couples KV cache capacity, workload shape, and scheduling — capacity planning from fixed throughput numbers overestimates what the server can sustain. Memory capacity IS serving capacity in a way classical queueing does not capture.
