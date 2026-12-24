# Wave: entry 1302 (2026-12-24)

## 1302. moe serving tax is decode-persistent: the expert-routing overhead weighs more heavily on decode than prefill across batch sizes — demystifying the moe tax — https://proceedings.mlsys.org/paper_files/paper/2026/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf
- Grade: A (peer-reviewed systematic measurement)
- Bucket: moe-serving. The MoE serving tax characterized: expert routing/dispatch overhead is higher and more persistent during decode than prefill — at batch 32 the tax reaches significant fractions of iteration latency. MoE decode pays for sparsity in dispatch overhead even as it saves in weight bytes: the net benefit depends on batch size and kernel efficiency, not architecture alone.
