# Wave: entry 3753 (2026-12-26)

## 3753. modern numa remote memory access costs only about 30 percent more than local versus up to 7x on older hardware: locality matters less than historical guidance assumes — measurement — https://dl.acm.org/doi/fullHtml/10.1145/2814328

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The numa penalty magnitude shift documented: decades of locality-optimization guidance inherited assumptions from hardware where remote access was 7x slower — modern interconnects compress the penalty making aggressive locality optimization less valuable and sometimes counterproductive. Numa tuning advice ages with hardware generations. Historical wisdom miscalibrates modern tradeoffs.
