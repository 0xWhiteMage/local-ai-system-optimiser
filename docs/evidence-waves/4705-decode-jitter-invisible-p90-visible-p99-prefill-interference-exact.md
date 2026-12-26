# Wave: entry 4705 (2026-12-26)

## 4705. decode jitters stay invisible in per-request p90 latency but reach p99 because prefill interference creates rare long iterations making tail latency the only honest decode health metric — measurement — https://arxiv.org/abs/2611.18392

- Grade: B+ (controlled measurement)
- Bucket: serving. The jitter visibility structure: prefill-decode interference is rare-but-severe so median latency looks healthy while tails degrade making p99 the diagnostic — invisible at p90. tail-only. percentile choice matters.
