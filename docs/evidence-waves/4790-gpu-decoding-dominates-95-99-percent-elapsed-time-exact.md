# Wave: entry 4790 (2026-12-26)

## 4790. gpu decoding dominates elapsed request time at 95-99 percent across output tiers while cpu-side rag stages consume only 2-5 percent making generation almost entirely gpu-serial — measurement — https://odr.chalmers.se/server/api/core/bitstreams/e9ac25f2-4a41-450d-8b04-a760ae51286e/content

- Grade: B+ (controlled measurement)
- Bucket: serving. The time distribution exact: nearly all request time is decode making end-to-end serving optimization decode optimization — 95-99% decode. decode-dominated. confirmed microarchitecturally.
