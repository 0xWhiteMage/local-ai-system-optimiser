# Wave: entry 3412 (2026-12-26)

## 3412. kv offload improves throughput 36 percent when decode is gpu-dominated but as little as 0.8 percent when cpu-bound where its value is context extension not speed — measurement — https://mpslab-asu.github.io/publications/papers/Khedkar2026CASES.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The offload-value inversion documented: the same feature is a throughput win or a no-op depending entirely on which side of the partition decode time sits. Even worse some measured gains are reallocation-cost artifacts not paging benefits. Offloading advice without partition analysis is noise.
