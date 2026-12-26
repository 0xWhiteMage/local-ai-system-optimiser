# Wave: entry 4561 (2026-12-26)

## 4561. memcg oom killer chose the first scanned process rather than the largest memory consumer when all processes shared the same oom score adj in production requiring upstream kernel fix — upstream commit — https://github.com/apritzel/linux/commit/9066e5cfb73cdbcdbb49e87999482ab615e9fc76

- Grade: A- (upstream kernel commit, production report)
- Bucket: linux-memory. The oom badness bug documented: victim selection degenerated to scan order under equal adjustments making kill choice arbitrary until kernel fix — oom picked scan order. Arbitrary victim. Kernel fixed.
