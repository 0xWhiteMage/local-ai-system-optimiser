# Wave: entry 1183 (2026-12-24)

## 1183. exo on linux runs cpu-only: dgx spark joins clusters as memory donor not gpu accelerator — corti deployment analysis — https://corti.com/borrowing-memory-not-speed-clustering-a-mac-studio-and-a-dgx-spark-with-exo/
- Grade: B (documented deployment reality, framework limitation current as of writing)
- Bucket: clustering-reality. The widely-shared exo Mac+Spark 2.8x demo relied on GPU prefill support absent from the Linux build — on stock DGX OS the Spark's GB10 sits idle in exo clusters, contributing only CPU and memory. Framework capability matrices, not hardware, determine cluster value; heterogeneous frameworks must be verified per-platform before deployment.
