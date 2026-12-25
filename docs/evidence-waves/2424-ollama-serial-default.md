# Wave: entry 2424 (2026-12-25)

## 2424. ollama num parallel defaults to 1: concurrent requests serialize — four parallel requests take 54.4s versus 24.6s when set — memory cost 2.0gb versus 1.5gb for parallel contexts — operator measurement — https://igprod.net/ollama-vs-llama-cpp
- Grade: B+ (operator measurement, current versions)
- Bucket: serving-config. The ollama concurrency default quantified with current versions: out of the box, simultaneous requests queue — parallelism is opt-in and costs memory per slot. Third replication of the engine-defaults-determine-concurrency evidence, now with exact numbers. User-facing guidance: concurrency is an explicit configuration decision in every engine, and the default is wrong for shared serving.
