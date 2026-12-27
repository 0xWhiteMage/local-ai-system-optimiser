# Wave: entry 9591 (2026-12-26)

## 9591. Systems analysis of MoE inference on commodity GPUs: expert parallelism generates intense inter-GPU token-routing traffic that assumes high-bandwidth peer-to-peer interconnects, but consumer GPUs offer only weak PCIe bandwidth and no P2P support — host-mediated transfers make the communication topology qualitatively different from datacenter NVLink systems, and the host itself must be elevated into the routing design to recover feasibility. MoE serving conclusions measured on NVLink hardware do not transfer to consumer multi-GPU rigs; the interconnect is part of the model architecture cost. https://arxiv.org/abs/2610.09424

- Grade: B+
- Bucket: measurement-validity
