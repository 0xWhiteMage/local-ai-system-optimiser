# Wave: entry 2598 (2026-12-25)

## 2598. ollama vram prediction over counts kv cache 4-8x for hybrid models: healthy runners evicted including keep alive permanent loads — engine memory estimation errors operationally significant — issue with measurements — https://github.com/ollama/ollama/issues/19463
- Grade: A- (operator measurement against engine internals)
- Bucket: inference-architecture. Engine memory accounting errors directly harm operation: the scheduler evicts working models because predicted memory is 2x reality. Engine memory estimates cannot be trusted — measured allocation differs structurally from prediction for hybrid architectures. Validates the doctor's measure-dont-estimate posture: memory planning must use actual allocated sizes not engine predictions.
