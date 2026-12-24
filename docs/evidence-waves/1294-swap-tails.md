# Wave: entry 1294 (2026-12-24)

## 1294. swap interference inflates tail latency while throughput survives: random synchronous stalls hit scheduling and decode control — swap-serving mitigation study — https://journal.kics.or.kr/digital-library/manuscript/file/107925/18%20Youngmi%20Baek%20202512-361-D-RN[latex]2.pdf
- Grade: B+ (controlled swap-stress experiment with percentile decomposition)
- Bucket: swap. Swap's serving signature measured: when anonymous pages are swapped out, prompt handling, token scheduling and decode-loop control stall on synchronous swap-in — throughput barely changes but tail latency degrades severely because stalls are random per-request. Swap interference is a tail-latency phenomenon invisible in throughput metrics — consistent with the project's swap monitoring design.
