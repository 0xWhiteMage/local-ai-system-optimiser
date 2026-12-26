# Wave: entry 3221 (2026-12-26)

## 3221. transparent hugepages on numa systems range from plus 109 percent to minus 43 percent across benchmarks on identical hardware: benefit and harm coexist with no one size fits all — measurement — https://files.usenix.org/s3fs-public/cdn/atc14-paper-gaud.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The original no-universal-thp result from usenix atc: the same systems show hugepages doubling some workloads and halving others — the variance is intrinsic to interaction with numa placement. A decade of subsequent evidence has reproduced both ends. The experimental tier for thp is not caution, it is the correct reflection of measured reality.
