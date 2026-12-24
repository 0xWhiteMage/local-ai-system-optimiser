# Wave: entry 1464 (2026-12-24)

## 1464. epyc channel-interleaving effects swing from minus 24 to plus 77 percent depending on cpu count: no stable winner across configurations — multi-level numa study — https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE07624989
- Grade: B+ (controlled comparative measurement)
- Bucket: numa. Interleaving variance measured: switching channel-interleave modes on EPYC swings performance from -24% to +77% depending on CPU count and configuration — the same knob is both poison and cure depending on topology. Memory-configuration effects at this magnitude are why universal memory-configuration advice fails: the hardware topology determines the sign of the effect.
