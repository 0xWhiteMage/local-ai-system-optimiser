# Wave: entry 3751 (2026-12-26)

## 3751. zswap measured benefit in database workloads comes mostly from the additional storage device not compression: the same swap file without compression captured most of the gain — measurement — https://github.com/Percona-Lab/zram-zswap-db-benchmark

- Grade: C+ (controlled measurement, percona lab)
- Bucket: linux-memory. The compression attribution error documented: zswap evaluations comparing against no-swap confound compression with added swap capacity — the marginal value of compression over equivalent swap is only about 6 percent beyond noise. Incompressible data makes zram useless at +10 percent then oom. Compressed swap evaluation requires controlling for capacity.
