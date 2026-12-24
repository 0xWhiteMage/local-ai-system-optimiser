# Wave: entry 1572 (2026-12-24)

## 1572. token streaming suffers head-of-line blocking: one lost packet stalls all future tokens for seconds even when later packets arrived — streaming measurement — https://arxiv.org/html/2401.12961v2
- Grade: A- (controlled measurement with packet traces)
- Bucket: streaming. Ordered TCP streaming's structural weakness: a single lost packet blocks rendering of ALL subsequent tokens until retransmission — measured stalls of 9 seconds on unstable networks, with 95th-percentile stalls inflating 377ms→3483ms. Token streaming's interactive feel is hostage to TCP ordering: packet loss in the middle of a response is a total stall, not a partial one.
