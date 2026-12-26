# Wave: entry 4145 (2026-12-26)

## 4145. khugepaged scan interval produces periodic latency spikes every 1.28 seconds: the background promotion machinery creates a rhythmic performance signature of stall — measurement — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf

- Grade: B+ (formal analysis measurement)
- Bucket: linux-memory. The khugepaged rhythm documented: periodic scanning creates latency spikes at scan intervals making thp cost time-correlated not random — the promotion machinery is a metronome of stalls. Scanning is rhythmic. Background promotion has a period.
