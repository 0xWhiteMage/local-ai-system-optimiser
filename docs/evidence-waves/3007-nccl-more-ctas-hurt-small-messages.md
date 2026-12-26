# Wave: entry 3007 (2026-12-26)

## 3007. nccl vendor documentation: more ctas than necessary decrease performance especially for small messages — the parallelism optimum is message-size-dependent with small decode shapes wanting fewer channels — vendor documentation — https://developer.nvidia.com/blog/understanding-nccl-tuning-to-accelerate-gpu-to-gpu-communication/

- Grade: A (vendor documentation)
- Bucket: networking. The communication-tuning inversion documented by the vendor: parallelism helps large transfers and hurts small ones — decode-shaped messages sit exactly in the regime where default tuning overshoots. Connects to the nccl-small-collective overhead evidence: for inference decode the cost model assumptions are wrong-direction. Vendor cost models optimize for training shapes, not decode shapes.
