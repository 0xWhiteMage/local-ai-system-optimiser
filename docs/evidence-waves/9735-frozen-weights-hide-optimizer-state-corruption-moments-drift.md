# Wave: entry 9735 (2026-12-26)

## 9735. Controlled decomposition of selective frozen-block post-training atop stock DeepSpeed ZeRO-2: frozen weights stay exact while no-decay AdamW moments silently drift — a multi-group recovery bug invisible in weight comparisons — and correcting the flat-partition inversion cuts reactivation error 18,884x at +8.60 GiB peak memory on 14B. Profiling shows backward time drops linearly per frozen prefix block independent of contiguity, forced input gradients erase 94.0% of inter-mask cost gaps, and scoring hooks add +457.8 ms per step with periodic updates causing 98.4% of the adaptive-selection runtime tax. Selective freezing trades hidden correctness risk for speed: the optimizer state, not the weights, is where the corruption lives. https://arxiv.org/abs/2612.40610

- Grade: A-
- Bucket: correctness-validation
