# Wave: entry 2257 (2026-12-25)

## 2257. dgx spark gpudirect rdma absence forces host staging: nccl copies through host-registered buffers adding memory copies in shared-memory architecture — audit — https://arxiv.org/html/2611.20289
- Grade: A- (implementation audit, replicating known limitation)
- Bucket: gb10-cluster. Third independent confirmation of the no-gdr structural limit: every cross-node transfer pays an extra memory copy through host memory, and in a unified-memory architecture those copies consume the same bandwidth inference needs. The c2c/shared-memory design trades cluster bandwidth for single-node simplicity. Structural — no configuration can fix it.
