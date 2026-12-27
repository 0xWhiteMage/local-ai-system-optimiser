# Wave: entry 6409 (2026-12-26)

## 6409. nvidia authored kernel commits extend cppc epp writes across register address spaces and document cpuinfo avg freq as the correct frequency readback under hardware controlled clocks confirming scaling cur freq reads are invalid on gb10 — vendor kernel commit — https://github.com/NVIDIA/NV-Kernels/commit/c00b83c6ad29

- Grade: A (vendor kernel commit)
- Bucket: linux-evidence. Cppcepp evidence vendor positive: nvidia maintains the epp write path itself and documents the correct frequency readback knob making frequency verification dependent on the right interface — cppc evidence.
