# Wave: entry 3009 (2026-12-26)

## 3009. chunked prefill uses a less efficient attention implementation than non-chunked flashattention2: even a single-pass chunk underperforms equivalent non-chunked prefill — implementation artifact not intrinsic cost — measurement — https://doi.org/10.1109/ipdps64566.2025.00108

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The chunking cost decomposition corrected: part of the measured chunked-prefill penalty is an implementation artifact — different attention kernels — not the scheduling cost itself. Comparisons of scheduling policies confound kernel selection with policy: the trade shape measured in production engines includes accidental inefficiency. Validates per-engine measurement because policy costs are implementation-dependent.
