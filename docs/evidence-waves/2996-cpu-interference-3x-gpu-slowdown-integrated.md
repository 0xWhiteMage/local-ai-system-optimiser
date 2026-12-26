# Wave: entry 2996 (2026-12-26)

## 2996. co-running memory-intensive cpu applications slow gpu kernels 3-3.3x on integrated cpu-gpu platforms despite exclusive gpu access: shared memory arbitration is the mechanism — measurement — https://drops.dagstuhl.de/storage/00lipics/lipics-vol106-ecrts2018/LIPIcs.ECRTS.2018.19/LIPIcs.ECRTS.2018.19.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: gb10. The unified-memory interference tax quantified: on shared-memory platforms cpu memory activity directly multiplies gpu kernel time — inference decode speed depends on everything else the cpu does. Validates the operational guidance against concurrent memory-heavy workloads during decode on gb10, strix halo, and apple silicon: the memory controller arbitrates and the gpu loses. Dedicated quiet systems are a performance feature.
