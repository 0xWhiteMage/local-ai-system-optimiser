# Wave: entry 3475 (2026-12-26)

## 3475. load imbalance across experts that harms prefill performance can benefit decode by activating fewer experts: the same routing distribution is a cost in one phase and a saving in the other — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: moe. The phase-opposite expert-activation effect documented: balancing objectives optimized for prefill degrade the decode phase that dominates cost. Even within one inference engine the correct load-balance target depends on which phase you price. The moe serving tax decomposes into phase-specific components no single policy addresses.
