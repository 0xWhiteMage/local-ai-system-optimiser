# Wave: entry 1644 (2026-12-24)

## 1644. os jitter sensitivity depends on application structure: the number of computational phases matters more than process or node count — processor cache topology dominates jitter impact — doe study — https://doi.org/10.1109/sbesc.2012.13
- Grade: B+ (controlled experiments)
- Bucket: os-noise. Jitter vulnerability is application-shaped: algorithms with more synchronization phases suffer disproportionately, and shared-cache topology dominates the hardware side. Inference serving with per-token synchronization points is inherently jitter-sensitive in a way batch throughput applications are not — another reason decode tails are noise-amplified.
