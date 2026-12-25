# Wave: entry 2501 (2026-12-25)

## 2501. context parallelism scales prefill near linearly even over commodity tcp networks: 93 percent parallelization efficiency at 128 gpus — communication overlaps attention compute — mlsys — https://proceedings.mlsys.org/paper_files/paper/2025/file/78834433edc3291f4c6cbbd2759324db-Paper-Conference.pdf
- Grade: A (mlsys peer-reviewed)
- Bucket: serving-config. The prefill-decode scaling asymmetry completed: prefill parallelizes across even slow interconnects because communication hides under compute — decode cannot, being latency-bound. This is why prefill-decode disaggregation is architecturally natural: the two phases want opposite topologies. The tp-decode-13x evidence gains its mirror image: scaling works where compute dominates.
