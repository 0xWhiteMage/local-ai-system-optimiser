# Wave: entry 1991 (2026-12-25)

## 1991. frequency inversion mechanism validated across 60 applications: scheduler placement on cold cores costs up to 56 percent — smove mitigation recovers most — usenix atc measurement — https://files.usenix.org/s3fs-public/cdn/atc20-gouicem.pdf
- Grade: A (peer-reviewed cross-application measurement)
- Bucket: cpu-topology. The frequency-inversion mechanism now quantified across a broad application suite: dozens to hundreds of milliseconds for an idle core to reach high frequency means placement decisions dominate short-task performance. Implication for inference hosts: the serial cpu path (tokenization, http, scheduling) is exactly the short-burst shape most vulnerable to inversion — mechanism-level support for the ttft doubling evidence.
