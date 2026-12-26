# Wave: entry 4713 (2026-12-26)

## 4713. model hot-swapping changes which model a gpu serves in 0.161-0.766 seconds versus 34.5-49.9 seconds cold start a 45-300x improvement making multi-tenant gpu sharing practical — measurement — https://zenodo.org/records/23912518/files/model-activation.pdf

- Grade: B+ (controlled measurement, H100 fleet)
- Bucket: serving. The activation-coldstart gap exact: cold start is two orders slower than warm activation making gpu-sharing economics entirely dependent on keeping models resident — 45-300x faster. residency is capacity. cold start fatal.
