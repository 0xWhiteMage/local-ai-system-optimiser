# Wave: entry 4621 (2026-12-26)

## 4621. multiquery attention scales to sequence lengths of 8192-32768 tokens with attention taking only 8-31 percent of total runtime making kv-cache-reducing architectures effectively eliminate the attention cost scaling problem — measurement — https://proceedings.mlsys.org/paper_files/paper/2023/file/c4be71ab8d24cdfb45e3d06dbfca2780-Paper-mlsys2023.pdf

- Grade: A (peer-reviewed measurement, MLSys, Google)
- Bucket: serving. The architecture solution documented: mqa reduces kv cache enough that attention stops dominating even at 32k context making architecture selection the fundamental attention optimization — mqa caps attention at 31 percent. Architecture-owned. Fundamental fix.
