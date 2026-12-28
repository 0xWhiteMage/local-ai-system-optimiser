# Wave: entry 9873 (2026-12-26)

## 9873. Quantum-equivariant circuit analysis with a gate-free correction: hardware noise singles out laboratory axes and breaks rotational equivariance, so a model trained in one orientation FAILS in another — the symmetry is a property of the mathematics, not of the device, and standard Pauli twirling does not help because it leaves dephasing untouched and cannot move through non-Clifford data rotations. Physical hardware systematically violates the symmetries assumed in algorithm design: invariance properties proven for the ideal model do not transfer to the noisy implementation, and correctness validation must test the broken-symmetry cases explicitly. The fix exploits equivariance itself — rotating the classical input carries to every noise location — suggesting noise-robustness can sometimes be recovered structurally rather than by error correction. Symmetry assumptions in computational design are empirical claims requiring hardware validation. https://arxiv.org/abs/2612.33086

- Grade: A-
- Bucket: correctness-validation
