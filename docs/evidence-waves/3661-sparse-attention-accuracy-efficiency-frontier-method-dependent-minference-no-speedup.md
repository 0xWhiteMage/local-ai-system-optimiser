# Wave: entry 3661 (2026-12-26)

## 3661. minference matches full attention accuracy at 64k yet provides no speedup while sampleattention achieves 99 percent accuracy with 1.24-2.36x speedup: sparse attention methods occupy different pareto points — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/2d04d97593c8c33d415337f408ed0e1b-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The accuracy-efficiency decoupling documented: accurate sparse attention is not automatically fast — pattern structure determines whether theoretical sparsity converts to wall-clock savings. Static patterns degrade accuracy 14 percent while adaptive ones preserve it. Method selection is both an accuracy and systems decision.
