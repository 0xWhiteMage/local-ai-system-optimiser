# Wave: entry 9816 (2026-12-26)

## 9816. Assembly-supervised learning study on 344,364 C functions: even with contrastive assembly supervision, static IPC estimation from source tops out at R-squared 0.759 on log-IPC — a quarter of variance unexplainable statically — and static analysers like llvm-mca need code that compiles, which AI-agent drafts often do not (only 2.8% of declaration-stripped functions compile). Static performance estimation is information-limited: dynamic effects dominate the residual, and the code most in need of performance screening — unfinished agent output — is exactly what static tools cannot process. There is no cheap static substitute for measurement: the performance signal agents need is the one they cannot get without execution. Performance verification requires running code, and harness cost is irreducible. https://arxiv.org/abs/2612.34470

- Grade: A-
- Bucket: measurement-validity
