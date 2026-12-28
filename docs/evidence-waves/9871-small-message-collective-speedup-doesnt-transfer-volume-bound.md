# Wave: entry 9871 (2026-12-26)

## 9871. HPX hierarchical-collective measurement across MPI, LCI, and TCP transports: restructuring flat collectives into k-nomial trees speeds up small-message operations by 8.0-28.7x on LCI and up to 107x on MPI, and large-message broadcast/reduce/allreduce by 10-198x — but the speedup does not translate to volume-bound collectives, the best tree arity depends on the parcelport, and native MPI broadcast remains 20x faster than the hierarchical implementation on LCI at 4B. Communication-library performance is transport-dependent and message-size-dependent simultaneously: no hierarchical configuration dominates, and the runtime-layer implementation can be 20x off the transport-native primitive despite algorithmic superiority. Collective benchmarks at one size or one transport licence no general conclusions — the performance space is at least three-dimensional and the regions invert. Layer-crossing optimisation claims need cross-layer measurement. https://arxiv.org/abs/2612.29707

- Grade: A-
- Bucket: measurement-validity
