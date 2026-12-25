# Wave: entry 2433 (2026-12-25)

## 2433. moe memory demand is 8.6x the flop equivalent dense model: dynamic memory from gating dominates, not just parameters — latency 15x slower despite equal flops — neurips measurement — https://proceedings.neurips.cc/paper_files/paper/2024/file/98bf3b8505c611ac21055dd9d355c66e-Paper-Conference.pdf
- Grade: A (neurips peer-reviewed)
- Bucket: inference-architecture. The moe memory tax mechanized: gating computation allocates and frees significant memory per step — the footprint is dynamic, not just parameter-count. Capacity planning by parameter count underestimates moe by nearly an order of magnitude. Explains part of the moe serving tax beyond bandwidth: allocation churn itself.
