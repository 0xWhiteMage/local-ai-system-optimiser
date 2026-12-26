# Wave: entry 2969 (2026-12-26)

## 2969. mglru placement asymmetry inverts reclaim order: file pages evict before aging runs because reclaim must pass through the aging gate — no intermediate stage exists between reclaim and parameter tuning unlike traditional lru — production analysis — https://doi.org/10.1145/3828523.3857058

- Grade: A- (peer-reviewed production analysis)
- Bucket: linux-memory. The mechanism behind the mglru swappiness bypass isolated: aging acts as a filter between the scan-weight arithmetic and actual eviction, so the knob and the outcome are decoupled by design. Architectural layering defeats operator intent: controls designed for the old mechanism survive in name but not in function. Validates read-only swappiness posture — the control no longer means what documentation says.
