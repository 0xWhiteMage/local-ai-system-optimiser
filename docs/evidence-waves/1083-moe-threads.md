# Wave: entry 1083 (2026-12-24)

## 1083. llama.cpp MoE offload threads: 10 beats 8 physical cores — lowvramlab — https://dev.to/lowvramlab_official/llamacpp-threads-for-moe-offload-10-beat-8-on-8-cores-c73
- Grade: B (single-system controlled comparison, repeated runs back-to-back)
- Bucket: folk-wisdom-measured. With MoE experts resident in system RAM, 10 generation threads beat 8 on an 8-core Ryzen by 10-25% — the folk rule "threads equals physical cores" is wrong for memory-bandwidth-bound expert loading, while --moe-cache-cpu-share cost 2-5x. Engine-owned, but confirms thread-count tuning is workload-shaped, not rule-based.
