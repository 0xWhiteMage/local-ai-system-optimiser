# Wave: entry 4004 (2026-12-26)

## 4004. linux swap latency is dominated by kernel lock contention during direct reclaim not device speed: dedicated delegation reduces average latency 11.5x on identical hardware — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/fast26-ahn.pdf

- Grade: A+ (fast peer-reviewed measurement)
- Bucket: linux-memory. The swap latency attribution overturned: swap slowness is substantially kernel software architecture not flash device limits — the swap path suffers the same lock-contention disease as other kernel memory paths. Swap performance is kernel-shaped. Memory pressure latency is software-made.
