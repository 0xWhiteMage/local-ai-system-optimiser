# Wave: entry 1810 (2026-12-25)

## 1810. cgroup memory wall mechanics measured: read-only file pages reclaim silently even massively over-limit while written anonymous memory goes straight to oom without swap; hitting the wall flips reclaim 100 percent synchronous — container memory experiments — https://www.hevs.cloud/blog/ai/llm-models-memory-cgroups/
- Grade: A- (controlled mechanism experiments)
- Bucket: containers. The clean-versus-dirty distinction determines what a memory limit does: page cache pressure reclaims invisibly, anonymous pressure kills. 3317 limit hits with zero oom kills for file-backed memory versus 387 kills for written memory — same wall, opposite outcomes. And podman's OOMKilled flag lies for exec'd processes — only kernel logs and memory.events tell the truth. Directly relevant to inference containers: model files mmap'd clean are safe under limits, kv-cache anonymous allocations are not.
