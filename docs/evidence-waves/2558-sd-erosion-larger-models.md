# Wave: entry 2558 (2026-12-25)

## 2558. speculative decoding speedup erosion amplified for larger models: batch 1 to 32 costs 4 percent speedup on 8b but 14 percent on 70b because multi gpu deployment is already compute bound — mlsys peer reviewed measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: inference-architecture. The speculative-decoding batch inversion replicated peer reviewed with a new scaling law: the larger the model the faster the speedup erodes with batch size, because big models are already compute bound at small batch. Sd is a single user interactive technique — serving deployments waste compute on rejected tokens exactly when compute is scarcest. Validation of the batch-1-technique framing at the strongest evidence tier.
