# Wave: entry 1776 (2026-12-25)

## 1776. kfd eviction root-caused in production: hiphostregister pages stay movable (vmpin 0), so compaction migrates them; every migration evicts all gpu queues process-wide — 922 seconds of eviction in 8 hours, freezes 30-79s — lmcache 8x mi350x analysis — https://github.com/LMCache/LMCache/issues/5361
- Grade: A (production root-cause with vmstat correlation)
- Bucket: amd-gpu. The compaction-stall detection's mechanism fully confirmed with tracer evidence: pinned-via-register memory is NOT pinned in the kernel's sense — userptr pages stay movable, and compaction cannot know. The eviction blast radius is process-wide across every visible GPU. evicted_ms counter is the diagnostic (readable without root) — exactly what the doctor already points at, now validated by the deepest production analysis yet.
