# Wave: entry 3851 (2026-12-26)

## 3851. the pure numa remote-access penalty never degrades single-threaded performance more than 20 percent even with all memory remote: congestion and sharing effects dominate over placement distance — measurement — https://dl.acm.org/doi/fullHtml/10.1145/2814328

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The numa-penalty magnitude bounded: pure distance costs little while multi-threaded contention on shared memory controllers costs much more — numa optimization is really congestion management not locality management. First-touch helps or hurts depending on sharing patterns. Numa tuning guidance is misdirected when it targets distance.
