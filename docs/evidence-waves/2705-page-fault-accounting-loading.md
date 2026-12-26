# Wave: entry 2705 (2026-12-26)

## 2705. model loading cost decomposed by fault accounting: 928 major faults equal disk reads, 161k minor faults for page table setup, 1.55s pure io penalty cold versus warm — three-mode isolation measurement — https://github.com/LeoRodrigues05/LLM-Frag/blob/master/docs/PHASE1_SUMMARY.md

- Grade: B (controlled measurement)
- Bucket: storage-loading. The mmap cost structure measured: minor faults dominate count (161k for page-table construction of a 3.6GB model) while major faults dominate time. The three-mode comparison isolates where time goes — mmap versus no-mmap is page-table construction overhead, direct-io versus mmap is page-cache machinery. 929k pages entering page cache per load is why mmap loading interacts with memory pressure at all — the mechanism behind the cuda-memfree-gap the doctor now detects.
