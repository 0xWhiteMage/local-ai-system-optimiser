# Wave: entry 9835 (2026-12-26)

## 9835. Verti-Channel HBM study: memory-on-processor stacking creates severe thermal constraints that layout determines — vertical channel realisation lowers peak DRAM temperature by 27.5 C on FLAME-MoE and 22.6 C on Llama-3.1 versus planar baseline with centralized TSVs, supporting 1.28x the normalized load before hitting the 105 C cap, while per-channel adaptive refresh cuts refresh operations up to 49.4% and memory energy 9.8%. Memory bandwidth in thermally-constrained stacks is a thermal-design property before it is a signaling property: the same silicon supports materially different sustainable loads depending on datapath layout, and thermal-aware placement is a first-order performance lever. Reported memory bandwidth assumes thermal conditions the layout may not sustain — memory-system measurement without thermal modelling overstates sustainable throughput. https://arxiv.org/abs/2612.32492

- Grade: A-
- Bucket: memory-hierarchy
