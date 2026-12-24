# Wave: entry 1237 (2026-12-24)

## 1237. the all-cores threads trap measured: full core count collapses decode 267x — sweet spot at two-thirds of cpus and the region above is unstable — thread sweep — https://workloft.ai/ships/llama-cpp-threads-trap-2026-06-25.html
- Grade: B+ (controlled thread sweep, three repetitions, decisive comparison re-run)
- Bucket: threading. CPU inference thread scaling measured on server silicon without efficiency cores: peak at 8 of 12 vCPUs; requesting all 12 collapses token generation 267x to half a token per second — reproducibly. Above the peak the region is unstable (variance explodes at 10 threads, partial recovery at 16): the default obvious choice lands exactly on the worst case. Contention, not heterogeneous cores, explains the cliff.
