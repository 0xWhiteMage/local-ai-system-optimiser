# Wave: entry 1762 (2026-12-25)

## 1762. model loading latency rises 38 percent when page cache falls to 45 percent of model size — the kernel eviction mechanism cannot detect model loading's temporal locality — fast26 ppc measurement — https://www.usenix.org/system/files/fast26-liu-yubo.pdf
- Grade: A (peer-reviewed systems measurement)
- Bucket: io-loading. Quantifies the page-cache capacity cliff for model loading: partial cache is disproportionately harmful because eviction decisions are blind to the reuse pattern. Model loading is an OS-cache-policy problem, not just a disk-speed problem — and memory reserved for KV cache directly steals load performance. The capacity interaction between serving memory and loading speed is now measured.
