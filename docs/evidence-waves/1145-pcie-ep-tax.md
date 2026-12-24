# Wave: entry 1145 (2026-12-24)

## 1145. thunderep: pcie consumer-gpu expert parallelism communication; nccl cpu-staging incurs redundant pcie transfers — arxiv 2609.40093 — https://arxiv.org/abs/2609.40093
- Grade: A (peer-reviewed, integrated into vLLM, three MoE models evaluated)
- Bucket: interconnect. On PCIe consumer GPUs all inter-GPU transfers traverse CPU memory; NCCL's CPU-staged ring incurs redundant PCIe transfers and contends with expert computation. Moving data through DMA engines removes compute contention — the consumer-multi-GPU communication tax is structural and explains measured multi-GPU scaling walls on PCIe systems.
