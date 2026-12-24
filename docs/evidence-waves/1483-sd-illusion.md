# Wave: entry 1483 (2026-12-24)

## 1483. speculative decoding speedups vanish at serving concurrency: verification dominates execution time and optimal draft length collapses to one when compute-bound — mlsys measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf
- Grade: A (peer-reviewed systematic evaluation)
- Bucket: speculative-decoding. The speculative-decoding illusion quantified: SD trades extra compute for latency, which works at small batch where compute is idle — but at serving concurrency the system is compute-bound and verification of rejected tokens dominates execution time. Optimal draft length collapses to 1 in the compute-bound regime. SD's published single-stream speedups don't transfer to production serving load — batch-size-conditional like everything else.
