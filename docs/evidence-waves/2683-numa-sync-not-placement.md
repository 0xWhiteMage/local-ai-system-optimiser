# Wave: entry 2683 (2026-12-26)

## 2683. weight placement is not enough: synchronisation dominates multi-node cpu decoding of ternary llms — interleaving yields only 48-55 percent of per-node bandwidth — numa distribute 2.44x versus 2.08x interleaved — measurement — https://arxiv.org/abs/2610.28620

- Grade: A- (controlled multi-platform measurement)
- Bucket: numa. The mechanism quantified across Ice Lake and Emerald Rapids: interleaving weights across nodes yields only 48-55 percent of the bandwidth available when every thread reads its own node — first-touch placement decisions are bandwidth decisions. llama.cpp --numa distribute reaches 2.44x single-node speed versus 2.08x interleaved. Cross-socket reads cost 38 percent on Ice Lake, 22-23 percent on Emerald Rapids. Yet placement is not sufficient — barrier synchronisation dominates the residual loss. Validates the NUMA read-only advisory: static placement matters enormously, dynamic correction is not the answer.
