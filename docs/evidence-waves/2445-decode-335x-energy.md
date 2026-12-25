# Wave: entry 2445 (2026-12-25)

## 2445. decode energy per token is 335x prefill energy per token at batch 1 short context: measured energy law fits r2 0.961 — kv context term quadratic in decode length — measurement — https://cs.stanford.edu/~vincewu8/neurips-energy-paper.pdf
- Grade: A (neurips measurement)
- Bucket: energy. The inference energy anatomy closed-formed: e_p 0.016 joules per prompt token versus e_c 5.37 joules per completion token — decode dominates energy exactly as it dominates time, because both are weight-bandwidth-bound per token. Energy optimization is decode optimization. Kv context energy grows quadratically — long generation costs energy superlinearly, matching the time cost structure.
