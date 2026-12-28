# Wave: entry 9864 (2026-12-26)

## 9864. IBM LLMFineTuningBench characterization of 30,920 fine-tuning experiments including failing configurations across four GPU types at 1-32 GPUs: job feasibility depends on workload properties with failure ratios rising from 52% at small batch sizes (16-64) to 95% at the largest (1,024); throughput grows only logarithmically with batch size; scaling is near-linear intra-node but collapses inter-node without fabric optimisation (0.26 versus 0.72 efficiency with RoCE); and system-level optimisation outweighs application-level (RoCE up to 2.9x versus Fast MoE 1.7x). The configuration space of real fine-tuning workloads is mostly infeasible: naive scaling choices fail more often than they run, and the failure boundary is workload-dependent not hardware-fixed. Benchmarks that report only successful configurations hide the dominant outcome — failure is the mode, success is the carving. Interconnect fabric is the largest single lever, bigger than any model-level optimisation measured. https://arxiv.org/abs/2610.40983

- Grade: A
- Bucket: measurement-validity
