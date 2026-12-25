# Wave: entry 1842 (2026-12-25)

## 1842. cudahostalloc freeze class: pinned allocation hangs the nvidia driver when contiguous high-order pages are unavailable — no oom signal exists because the kernel is stuck in uninterruptible io; escape is GGML_CUDA_NO_PINNED=1 — gpumod findings — https://jaigouk.com/gpumod/research/20260525_oom_protection_findings/FINDINGS/
- Grade: A- (controlled reproduction measurements)
- Bucket: memory-management. The freeze is not oom — it is a fragmentation-driven driver hang: pinned host allocation needs contiguous high-order pages, and the search stalls the kernel in uninterruptible io where no userspace protection (systemd-oomd, memory.high, psi) can even observe it. Memory fragmentation is therefore a hard-freeze risk factor on nvidia systems independent of capacity. Empirically validated preflight: model x 1.1 + 1 gb memavailable. Directly connects the compaction/fragmentation evidence chain to the freeze incidents.
