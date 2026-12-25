# Wave: entry 1786 (2026-12-25)

## 1786. kernel fusion eliminates global memory round trips: each fusion removes one launch plus one memory round trip, dominant in decode where kernels are short — epilogue fusion alone worth 12.9 percent at inference sizes — apple metal measurements — https://arxiv.org/abs/2606.12765
- Grade: A- (reverse-engineered hardware measurement)
- Bucket: gpu-compute. The decode kernel-launch overhead mechanism quantified on apple silicon: individual decode kernels are so short that launch and memory round trips dominate — fusion wins because it eliminates round trips, not because it improves compute. Explains why engine quality diverges so much on identical hardware (the 11.5x framework spread): memory traffic shaping is the whole game on unified memory.
