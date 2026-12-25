# Wave: entry 2168 (2026-12-25)

## 2168. moe serving tax is 2-3x versus flop-equivalent dense: load imbalance that harms prefill can benefit decode by activating fewer experts — systematic study — https://proceedings.mlsys.org/paper_files/paper/2026/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf
- Grade: A (peer-reviewed systematic study)
- Bucket: gpu-inference. The moe efficiency story complicated: sparsity isn't free — serving overheads eat much of the compute advantage, and the tax splits differently across phases. The counterintuitive decode-benefit from imbalance inverts conventional load-balancing wisdom. Moe still wins on bandwidth-bound hardware (fewer bytes per token) but the margin is smaller than parameter arithmetic suggests.
