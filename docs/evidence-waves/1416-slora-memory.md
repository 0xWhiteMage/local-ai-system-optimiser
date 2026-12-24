# Wave: entry 1416 (2026-12-24)

## 1416. multi-lora serving collapses without unified memory management: naive serving drops 5x throughput by 200 adapters while managed serving holds steady — s-lora measurement — https://proceedings.mlsys.org/paper_files/paper/2024/file/906419cd502575b617cc489a1a696a67-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: serving-memory. Adapter-serving scaling anatomy: naive batched-matrix-multiplication serving collapses from 1.7 to 0.1 req/s as adapters scale 20→200 while unified-memory-managed serving holds at 1.4 — the bottleneck is memory management of thousands of small adapter weight sets, not compute. PEFT-style naive loading goes OOM at 100 adapters. Multi-model density is a memory-systems problem.
