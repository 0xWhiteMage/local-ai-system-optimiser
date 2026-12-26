# Wave: entry 6013 (2026-12-26)

## 6013. measured issue report finds strix halo gfx1151 rocblas kernels delivering 2 to 6x worse matmul performance than gfx1100 kernels on the same hardware making kernel architecture selection a first order amd inference variable invisible in benchmarks — measured issue report — https://github.com/ggml-org/llama.cpp/issues/13565

- Grade: B+ (measured issue report)
- Bucket: amd-evidence. Rocm kernel selection evidence: wrong arch kernels cost 2 to 6x making amd inference performance dependent on exact kernel target matching beyond the tuning confound — rocm evidence hardened.
