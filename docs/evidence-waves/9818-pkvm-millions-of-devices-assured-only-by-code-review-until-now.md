# Wave: entry 9818 (2026-12-26)

## 9818. First machine-checked verification of the pKVM hypervisor protecting security-critical Android workloads: a lowvisor deployed on millions of devices was assured until now only through code review and testing — the strongest-production-deployment-to-verification gap yet documented in mainstream systems software. The proofs cover confidentiality and integrity of protected VM CPU and memory state against a malicious host plus conditional virtualization equivalence, a reformulation of the Popek-Goldberg property achievable without verifying all of KVM. Deployment scale and assurance depth are uncorrelated in practice: the most widely-deployed isolation boundaries are typically the least formally verified, because verification lags shipping by years. Code review and testing did not constitute evidence of the security property the system exists to provide. https://arxiv.org/abs/2612.35739

- Grade: A
- Bucket: correctness-validation
