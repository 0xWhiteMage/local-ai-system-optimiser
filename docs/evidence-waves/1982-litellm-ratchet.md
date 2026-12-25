# Wave: entry 1982 (2026-12-25)

## 1982. litellm rss growth bisected to glibc arena ratchet driven by failed writes: allocator retains legitimately-requested memory — zero-traffic phases still grow — production bisection — https://github.com/BerriAI/litellm/issues/38193
- Grade: A- (version-differential bisection with controlled reproduction)
- Bucket: memory-hardware. Mechanism confirmation of the fragmentation-not-leaks pattern: the allocator ratchets at its high-water mark, so memory that was legitimately used once is never returned — and the trigger was failure paths (queued writes) not normal traffic. Steady-state load alone reproduced nothing; the leak only appears under error conditions. Diagnostic implication: growth that only manifests during outages is invisible to steady-state testing. Matches the glibc-never-returns-memory evidence with a production-authenticated instance.
