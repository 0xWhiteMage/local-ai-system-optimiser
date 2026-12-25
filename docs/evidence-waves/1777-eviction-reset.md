# Wave: entry 1777 (2026-12-25)

## 1777. gpu resets from eviction bursts: 107 full queue evictions in 40 seconds, 475 in 50 minutes, all from kcompactd migrating rocm-registered host memory; firmware scheduler timeout on queue removal resets the card and loses all vram — rdna4 production analysis — https://github.com/mattbucci/2x-R9700-RDNA4-GFX1201-sglang-inference/issues/64
- Grade: A- (ftrace-instrumented production analysis)
- Bucket: amd-gpu. The failure escalation chain documented: compaction eviction doesn't just stall — at sufficient frequency the firmware queue-removal times out and the driver RESETS the card, losing all VRAM. ROCm's own runtime allocates host memory movable-and-shared, so the exposure is structural, not user error. The compaction trade-off is sharper than latency: it is a reliability hazard on multi-GPU AMD serving.
