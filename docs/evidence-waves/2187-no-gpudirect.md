# Wave: entry 2187 (2026-12-25)

## 2187. dgx spark does not support gpudirect rdma: gpu-allocated memory cannot be coherently accessed by pcie devices — all nccl transfers stage through host-registered buffers adding copies — cluster measurement — https://arxiv.org/html/2611.20289v1
- Grade: A- (audited cluster measurement, 148 launches)
- Bucket: gb10-platform. A structural gb10 cluster limitation documented: no gpudirect means every inter-node tensor-parallel transfer pays host-staging copies — on a platform where cpu and gpu share memory anyway. The unified-memory architecture inverts the usual rdma path. Cluster inference on sparks carries an interconnect overhead discrete-gpu clusters don't have — explains part of the tp scaling ceiling on this hardware.
