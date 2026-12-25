# Wave: entry 2553 (2026-12-25)

## 2553. upstream llama cpp hugepages opt in reduces total runtime 27-37 percent and raises generation 3-12 percent on madvise systems: glibc already does it by default — measured pull request — https://github.com/ggml-org/llama.cpp/pull/34059
- Grade: A- (upstream measured integration)
- Bucket: memory-management. Direct upstream replication of the thp madvise benefit for inference: hugepage backing measurably accelerates cpu inference end to end, and modern glibc already does it transparently for large allocations. The thp evidence continues accumulating in the beneficial direction for madvise mode — the target's conservative default remains justified by unified memory freeze risk, but the madvise value for pure cpu inference is now upstream-validated.
