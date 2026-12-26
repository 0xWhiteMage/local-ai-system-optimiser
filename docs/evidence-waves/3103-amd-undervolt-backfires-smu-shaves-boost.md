# Wave: entry 3103 (2026-12-26)

## 3103. amd gpu undervolting reduces inference throughput 4.5 percent regardless of magnitude: the smu treats any vddgfx offset as a stability hint and shaves boost frequencies — measured on r9700 inference — https://github.com/daimonionnn/amd-r9700-vllm-and-tuning-toolkit/blob/main/docs/r9700-oc-uv-findings.md

- Grade: B (controlled measurement)
- Bucket: amd-hardware. The undervolting inversion documented: the power-saving modification costs performance unconditionally because the firmware cannot distinguish stable undervolts from unstable ones — the silicon vendor conservative response defeats user tuning. Direct validation of the amd undervolting prohibition: the mechanism is firmware-level and unavoidable. Firmware mediates between user intent and hardware behavior.
