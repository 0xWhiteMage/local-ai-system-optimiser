# Wave: entry 4772 (2026-12-26)

## 4772. model activation preserves bit-exact tensors and deterministic outputs while changing models in 0.161-0.766s versus 34.5-49.9s cold start enabling gpu sharing without correctness loss — measurement — https://zenodo.org/records/23912518/files/model-activation.pdf

- Grade: B+ (controlled measurement, H100)
- Bucket: serving. The activation correctness guarantee: hot-swapping is not approximate but bit-exact making sharing-safe activation a solved correctness problem — bit-exact. deterministic. deployment-ready.
