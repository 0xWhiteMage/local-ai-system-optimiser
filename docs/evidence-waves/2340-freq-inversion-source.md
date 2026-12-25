# Wave: entry 2340 (2026-12-25)

## 2340. frequency inversion documented in kernel compilation: scheduler places threads on cold cores needing dozens-to-hundreds of milliseconds to ramp — 3-line fix exists — atc measurement — https://files.usenix.org/s3fs-public/cdn/atc20-gouicem.pdf
- Grade: A (peer-reviewed)
- Bucket: kernel-config. The frequency-inversion mechanism at source: per-core independent frequencies create a placement trap the scheduler doesn't understand. Relevant to bursty inference preprocessing: the mainline scheduler still lacks frequency awareness. Small kernel changes can fix it — but deployment requires kernel patching, out of scope. Explains residual variance even with correct governor selection.
