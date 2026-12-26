# Wave: entry 4241 (2026-12-26)

## 4241. direct reclaim latency reaches 6378ms maximum with 36ms average under memory pressure: reclaim is a severe tail latency source that stalls applications for seconds — measurement — https://mail-archive.com/linux-kernel@vger.kernel.org/msg2115781.html

- Grade: B+ (kernel trace measurement)
- Bucket: linux-memory. The reclaim tail quantified: direct reclaim stalls reach six seconds making memory pressure a catastrophic latency source not a gradual slowdown — reclaim is a wall. Applications stop. Memory pressure is latency poison.
