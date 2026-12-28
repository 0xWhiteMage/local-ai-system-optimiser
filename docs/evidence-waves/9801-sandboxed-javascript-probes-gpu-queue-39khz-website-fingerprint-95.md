# Wave: entry 9801 (2026-12-26)

## 9801. Attack measurement across four machines: sandboxed JavaScript can actively probe the shared GPU command queue through ordinary web APIs exploiting browser-specific synchronization behaviour, achieving 4.5-39.1 kHz sampling rates — over two orders of magnitude faster than display-refresh-bound probes — enabling video fingerprinting at 63.3-94.0% top-1 on 50 videos and website fingerprinting at 89.0-94.6% top-1 on 100 sites. Browser isolation and timing-precision restrictions do not close GPU contention channels: the GPU queue is an unprotected cross-domain observable reachable from the least privileged execution context. Graphics-stack resource sharing is a side-channel surface that web security models do not account for — mitigations written for CPU timing do not transfer. https://arxiv.org/abs/2612.21982

- Grade: A
- Bucket: security-privacy
