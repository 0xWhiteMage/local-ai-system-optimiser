# Wave: entry 1547 (2026-12-24)

## 1547. fork of large processes fails under heuristic overcommit even with memory free: a 38gb process can't fork on a 64gb system — kernel behavior analysis — https://lkml.iu.edu/hypermail/linux/kernel/0902.2/00155.html
- Grade: B+ (kernel-developer analysis with concrete case)
- Bucket: memory-management. The fork-overcommit interaction: Linux heuristic overcommit mode checks whether fork's potential copy-on-write duplication fits — a 38GB inference process can fail to fork on a 64GB machine despite most memory being untouched copy-on-write. Large-model serving with fork-based workers hits this wall; MADV_DONTFORK on weight regions is the mechanism-level workaround.
