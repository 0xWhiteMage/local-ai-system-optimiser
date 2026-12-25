# Wave: entry 1797 (2026-12-25)

## 1797. gb10 clock knee independently replicated on two nodes with vllm tp2 serving: capped 2200 mhz — power 63.1 to 40.1w, thermals 90 to 78c, throttling eliminated, decode within noise, cold prefill +3.9 percent — vllm tp2 measurement — https://github.com/agjs/gb10-clock-cap
- Grade: A (operator measurement, paired, two machines)
- Bucket: gpu-power. CROSS-SYSTEM replication of the 2200 knee: the project's gpu ceiling recommendation now confirmed by three independent operators on three hardware units across two inference engines. New precision: prefill cost quantified (+3.9% at 2200, +8.1% at 2000) — decode-only benchmarking hides the compute-bound cost, so the knee choice depends on long-context prefill mix. Stock is power-limited to ~2455 not the 3003 spec: the cap is a 9% clock reduction, not 27%.
