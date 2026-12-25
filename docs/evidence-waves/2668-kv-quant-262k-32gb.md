# Wave: entry 2668 (2026-12-25)

## 2668. kv cache quantization enables fitting 262k context in 32gb mac: q8 kv halves memory versus f16, flash attention required for quantized kv — compute buffer oom boundary mapped — operator measurement — https://blog.lightsoutlabs.ai/posts/running-qwen36-35b-a3b-on-a-32gb-m4-mac-mini/
- Grade: B+ (operator measurement)
- Bucket: inference-architecture. Memory fit engineering measured on constrained hardware: the compute buffer scales with ubatch and kv element size — memory budgeting is a three way fit between weights, kv format, and compute buffer. Kv quantization is capacity enabling on unified memory, consistent with the goodput frame — but note decode cost small (23.5 versus 22.4 at q4) — replication of the kv quantization capacity mediated value evidence on apple silicon.
