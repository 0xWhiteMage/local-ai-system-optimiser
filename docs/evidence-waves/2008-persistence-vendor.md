# Wave: entry 2008 (2026-12-25)

## 2008. gpu initialization costs 1-3 seconds per gpu from ecc scrubbing alone: vendor documents the startup latency and state-loss mechanics — nvidia driver documentation — https://docs.nvidia.com/deploy/driver-persistence/latest/overview.html
- Grade: A (vendor documentation)
- Bucket: gpu-lifecycle. Vendor-grade confirmation of the initialization cost and its cause: ecc scrubbing on every init, plus loss of non-persistent driver state on deinit. On headless linux — exactly the inference-server configuration — the driver initializes and deinitializes per application lifecycle unless a client persists. Vendor-documented, bounded, reversible: persistence-mode enabling is one of the few mutating settings with the full evidence ladder — already reflected in the project posture.
