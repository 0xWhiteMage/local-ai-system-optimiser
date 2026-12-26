# Wave: entry 4601 (2026-12-26)

## 4601. zswap rejects pages compressing to more than 2990 bytes because metadata overhead exceeds savings at 73 percent of a 4kb page making incompressible memory a hard floor on compression savings — production implementation — https://doi.org/10.1145/3297858.3304053

- Grade: A (production implementation, Google WSC)
- Bucket: linux-memory. The compression floor exact: pages that compress poorly are worse than uncompressed because metadata costs exceed the saving making compressed memory savings content-dependent with hard cutoff — 2990 bytes floor. Content-dependent. Hard cutoff.
