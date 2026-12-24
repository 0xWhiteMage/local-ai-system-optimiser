# Wave: entry 1647 (2026-12-24)

## 1647. unified memory cost attribution is fragile: ownership lifecycle and timing-window choices change reported overheads and policy rankings — early lessons dgx spark — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost172s2-file2.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. Unified-memory benchmarking has confounds discrete-GPU benchmarking does not: cold first-touch versus steady reuse are distinct regimes, setup/teardown can dominate lifecycle cost, and CPU-GPU cost attribution conflates in shared pool measurements. Roofline analysis cannot separate memory-policy costs on shared-memory architectures. Any single-number GB10 memory benchmark is methodology-bound.
