# Wave: entry 4114 (2026-12-26)

## 4114. ddr5 on-die ecc reduces memory-intensive application performance 5-10 percent through doubled write latency and read-modify-write overhead: error correction is not free on modern memory — measurement — https://doi.org/10.1145/3581784.3607081

- Grade: A (peer-reviewed hardware analysis)
- Bucket: linux-memory. The ddr5 ecc tax quantified: on-die error correction forces read-modify-write for partial writes and doubles write-to-write latency making ecc a measurable performance cost not just a reliability feature — memory reliability has a bandwidth price. Ecc is not free. Correction costs throughput.
