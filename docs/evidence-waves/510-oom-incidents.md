# Wave: entries through 511 (2026-12-24)

510. production OOM incidents validating the memory-only policy (B+ post-mortems): FlashInfer JIT ate 44 GiB in 61 seconds; MemoryMax never applied because CUDA allocations are not cgroup-charged and earlyoom never fired because its ANDed swap threshold stayed satisfied — the exact failures the project's design addresses

511. vLLM 3AM OOM case study (B production): intermittent OOMKills from a stable baseline at lowest traffic — kubernetes memory accounting and CUDA memory interact poorly
