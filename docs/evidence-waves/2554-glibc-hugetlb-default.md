# Wave: entry 2554 (2026-12-25)

## 2554. glibc malloc hugepage tunable controls default large allocation backing: stock glibc 2.43 already uses huge pages making explicit madvise redundant — measured comparison — https://github.com/ggml-org/llama.cpp/pull/34059
- Grade: A- (measured comparison)
- Bucket: memory-management. The allocator layer already moved: glibc's malloc uses huge pages for large allocations by default in current versions — part of the distribution-level thp benefit arrives through the allocator regardless of application opts. The benefit of application-level madvise is libc-version-dependent: replication of the allocator-determined-thp-suitability evidence inside the benefit direction.
