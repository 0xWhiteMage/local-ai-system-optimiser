# Wave: entry 3367 (2026-12-26)

## 3367. kswapd spins at 100 percent cpu indefinitely when nodes are unreclaimable — observed at facebook and fixed upstream: reclaim can consume entire cores doing nothing — kernel commit — https://github.com/torvalds/linux/commit/c73322d0

- Grade: A (upstream kernel fix with production evidence)
- Bucket: linux-memory. The kswapd-runaway mechanism documented: when memory cannot be reclaimed the reclaim loop itself becomes the load — burning cpu while freeing nothing. Memory pressure creates a second-order cost in the machinery meant to relieve it. Replicated in the cloudflare rstat finding: kernel memory infrastructure self-interference is a recurring production pattern.
