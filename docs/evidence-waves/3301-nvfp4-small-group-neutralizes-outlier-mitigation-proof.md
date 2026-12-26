# Wave: entry 3301 (2026-12-26)

## 3301. nvfp4 small group size provably neutralizes traditional outlier mitigation techniques and mxfp4 power-of-two scale quantization severely degrades accuracy: fp4 is not an automatic upgrade over int4 — proof and measurement — https://proceedings.iclr.cc/paper_files/paper/2026/file/b87bb4f6346d727b265088235e5bc389-Paper-Conference.pdf

- Grade: A (peer-reviewed proof and measurement)
- Bucket: quantization. The fp4 format limitations established: format properties interact with mitigation techniques — what works for int4 fails structurally on fp4. Speedups reach 2.2-4x end-to-end only with format-specialized methods. Validates the fp4-bandwidth-not-quality position: the format advantage is memory traffic, and realizing accuracy requires bespoke techniques per format.
