# Wave: entry 9858 (2026-12-26)

## 9858. ePass analysis of the eBPF static verifier: the verifier analysis is imprecise and rejects many valid programs, and its decision depends on BOTH the compiler and the kernel version — a working program can fail to load after a benign change to either, so acceptance is not a property of the program but of a program-compiler-kernel triple. Static verification also leaves safety gaps: some properties are inherently dynamic, and a verifier bug lets an unsafe program run with kernel privilege. Deployed kernel extensibility safety is a moving-target conjunctive property — the same bytecode is safe on one kernel and unloadable-or-unsafe on another, so no static artifact carries its assurance across versions. Verified-at-build-time is not verified-at-run-time when the verifier itself is part of the moving system. Version-skew in verification infrastructure silently reclassifies working software as broken. https://arxiv.org/abs/2612.33756

- Grade: A-
- Bucket: correctness-validation
