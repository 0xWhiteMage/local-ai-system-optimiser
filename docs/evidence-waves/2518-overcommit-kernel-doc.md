# Wave: entry 2518 (2026-12-25)

## 2518. kernel overcommit accounting rules documented: heuristic default refuses only wild allocations — strict mode guarantees but costs headroom — kernel documentation — https://docs.kernel.org/mm/overcommit-accounting.html
- Grade: A+ (kernel documentation)
- Bucket: memory-management. The reference documentation for the overcommit trade space: the default is heuristic — it neither guarantees memory nor prevents kills. Inference capacity planning under default overcommit has no allocation guarantee whatsoever: the oom killer is the only backstop, and it's the one that kills the largest process — often the inference server itself. Connects to the oom-kills-largest-rss evidence with the policy framework.
