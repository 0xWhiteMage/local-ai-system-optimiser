# Wave: entry 2273 (2026-12-25)

## 2273. numa shard strategy nearly tripled decode on dual epyc: 13.8-18.9 to 49-53 tok/s at 1m context — measured — https://github.com/ikawrakow/ik_llama.cpp/issues/3171
- Grade: B+ (operator measurement)
- Bucket: numa. The right numa strategy is transformative when correct: tensor sharding matched to ccd topology triples throughput. But it required engine-level implementation (a fork's --numa shard) — not achievable through system tuning. Reinforces the boundary: numa benefits are real but live in engine implementation, while os-level numa knobs measure harmful or null. The project posture is evidence-aligned.
