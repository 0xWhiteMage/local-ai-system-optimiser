# Wave: entry 2526 (2026-12-25)

## 2526. production inference at scale violates latency slos for 5.34 percent of ttft and 1.18 percent of tpot: system induced tail latency distinct from semantic variance — 14m requests daily — osdi measurement — https://www.usenix.org/system/files/osdi26-wu-haonan.pdf
- Grade: A (osdi peer-reviewed production measurement)
- Bucket: serving-config. The production tail-latency reality quantified at scale: even well-run services violate per-token slos for one percent of tokens — occasional slow tokens are one-off events, offline reproduction ineffective. User experience is shaped by the tail, and the tail is system noise. Validates capacity headroom as latency insurance with production magnitude.
