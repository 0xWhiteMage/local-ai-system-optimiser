# Wave: entry 2245 (2026-12-25)

## 2245. programmable page cache prefetch achieves 79 percent faster model loading than native: io template-based prefetch saturates ssd — fast26 — https://www.usenix.org/system/files/fast26-liu-yubo.pdf
- Grade: A (peer-reviewed FAST)
- Bucket: memory-management. The model-loading optimization frontier: kernel page-cache policy is the lever — access-pattern-aware prefetching nearly doubles load speed. Eager loading captures only part (32% slower than template-based) because it can't sequence precisely. Confirms and extends the project's readahead/directio evidence: loading performance is policy-determined, not hardware-bound.
