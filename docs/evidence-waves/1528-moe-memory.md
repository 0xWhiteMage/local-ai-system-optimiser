# Wave: entry 1528 (2026-12-24)

## 1528. moe memory footprint reaches 8.6x dense equivalents with dynamic allocation spikes from gating reordering — moe memory analysis — https://proceedings.neurips.cc/paper_files/paper/2024/file/98bf3b8505c611ac21055dd9d355c66e-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: moe-serving. MoE memory isn't just bigger statically: dynamic memory allocated during gating/reordering spikes and frees nearly instantaneously — allocator pressure is part of the tax. Memory-capacity planning for MoE serving must account for transient peaks above the steady-state footprint.
