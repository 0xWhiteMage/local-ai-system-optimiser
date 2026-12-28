# Wave: entry 9796 (2026-12-26)

## 9796. GPU-precision measurement on tensor-network operator dynamics up to 21x21 lattices: mixed-precision SVD/QR makes steps about 5x faster on one card while landing closer to double precision — but more importantly, a dramatic one-step jump in the estimated Pauli weight traces to the estimator, not the physics: exact contractions show no jump, and the artifact comes from a diagonal-only shortcut whose exact value goes wrong on lattices with loops plus restarted messages; internal inconsistency — the weight map jumps while the autocorrelation stays smooth — is what exposes it. Simulation observables are estimates with their own failure modes: dramatic physical-looking features can be pure estimator artifact, and cross-checking internal consistency of multiple observables is the only in-situ detection that does not require exact ground truth. https://arxiv.org/abs/2612.27778

- Grade: A-
- Bucket: correctness-validation
