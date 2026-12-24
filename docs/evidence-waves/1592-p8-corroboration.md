# Wave: entry 1592 (2026-12-24)

## 1592. the multi-gpu p8 memory-clock trap corroborated on independent hardware: 12x rtx 4090 decode stuck at 7 tok/s until clocks locked, then 108.7 tok/s — memory lock contributed the final 7x — unsloth production report — https://github.com/unslothai/unsloth/issues/22281
- Grade: B+ (independent reproduction with measurements)
- Bucket: gpu-power. Cross-system corroboration of the P8 trap: layer-split multi-GPU decode keeps each GPU idle most of the time, so the driver never leaves P8 (210MHz core / 405MHz memory) and memory-bandwidth-bound decode collapses. Locking memory clocks alone is worth more than locking core clocks — 15.1 to 108.7 tok/s. The measurement trap compounds: default llama-bench prompt processing briefly wakes the GPUs, masking the decode collapse. Second independent system now confirms — the trap is real cross-system evidence.
