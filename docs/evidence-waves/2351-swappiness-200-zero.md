# Wave: entry 2351 (2026-12-25)

## 2351. swappiness 200 sets file-page scan weight to zero: the full semantic scale documented — dual-list scan weights are direct tradeoffs — kernel documentation — https://doi.org/10.1145/3828523.3857058
- Grade: A (kernel documentation)
- Bucket: memory-management. The swappiness semantics completed: at maximum the kernel scans zero file pages — anonymous-only reclaim. For mmap-heavy inference this is precisely backwards (protecting files means LOW swappiness values). Documents the exact arithmetic of the earlier inversion finding: the correct swappiness for inference file-protection is low, for zram systems is high — the parameter is a file-versus-anon dial, not a swap-eagerness dial.
