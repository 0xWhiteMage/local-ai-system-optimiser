# Wave: entry 2046 (2026-12-25)

## 2046. occupancy normalization varies 5x by denominator: 7.6 warps per sm is 12 percent of architectural limit but 95 percent of kernel resource cap — both correct — hopper measurement — https://arxiv.org/abs/2609.12923
- Grade: A- (controlled kernel-level measurement)
- Bucket: measurement. The occupancy confusion mechanized: inference kernels typically cap at 8-12 warps per sm by resource use, far below the 64 architectural limit — so low occupancy relative to architecture is actually near-saturation for the kernel. Colocation decisions or efficiency judgments using the wrong denominator are wrong by 5x. Directly supports the 15.8x colocation error evidence: resource-cap-aware analysis is mandatory.
