# Wave: entry 5758 (2026-12-26)

## 5758. multi gen lru drives kswapd to 100 percent cpu with symmetrical swap in out churn on multi numa production systems making the newer reclaim implementation actively harmful under some memory pressure patterns — reproducible production measurement — https://www.spinics.net/lists/linux-mm/msg361464.html

- Grade: B (reproducible production measurement)
- Bucket: memory-evidence. Mglru production failure: scan cost plus churn makes the newer reclaim path harmful under pressure on large numa systems keeping kernel memory management read only — measured.
