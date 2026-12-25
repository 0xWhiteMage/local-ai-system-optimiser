# Wave: entry 2460 (2026-12-25)

## 2460. intel npu decodes slower than the integrated gpu on meteor lake: 339 versus 273 ms per token on 8b — npu marketing does not translate to decode performance — measurement — https://arxiv.org/abs/2412.11053
- Grade: B+ (controlled measurement)
- Bucket: hardware. The npu-for-inference reality check: dedicated ai silicon loses to the gpu on memory-bound decode because decode is bandwidth-limited and both share the same memory. Tops marketing is compute; decode needs bandwidth. Device selection for inference is a bandwidth question — replication of the bandwidth-determines-decode evidence across a new accelerator class.
