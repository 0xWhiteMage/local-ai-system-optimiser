# Wave: entry 2123 (2026-12-25)

## 2123. speculative decoding speedup systematically collapses with batch size: 1.73x at batch 1 to 1.21x at batch 128 — verification dominates as systems go compute-bound — mlsys measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf
- Grade: A (peer-reviewed systematic measurement)
- Bucket: serving-config. The speculative-decoding boundary mapped across the full operating space: it is a batch-1 technique. Speedup decays monotonically with batch and with model size — multi-gpu large-model serving is compute-bound even at small batches, leaving nothing for verification. Production high-throughput serving and speculative decoding are largely mutually exclusive operating points. Interactive single-user inference is where it lives.
