# Wave: entry 1226 (2026-12-24)

## 1226. speculative decoding speedup collapses with batch size: 1.73x at batch 1 falling to 1.21x at batch 128 — production vllm study — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf
- Grade: A (peer-reviewed, first production-engine systematic study)
- Bucket: speculative-decoding. First systematic SD study on production vLLM: verification dominates execution, and speedups collapse with scale — 1.73x at batch 1 becomes 1.21x at batch 128 because compute-bound serving makes rejected-token verification costly. SD is a low-batch technique: at serving scale its value largely evaporates — observed speedups fall well short of theoretical upper bounds.
