# Wave: entry 3590 (2026-12-26)

## 3590. halving memory bandwidth roughly doubles cpu inference time and limiting to 10 percent increases token time tenfold: cpu decode is linearly bandwidth-proportional across the full range — measurement — https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-12.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-inference. The bandwidth-decode linearity measured directly via bandwidth allocation control: no plateau no knee — decode time is inversely proportional to bandwidth across the entire range. Memory bandwidth allocation is decode-rate allocation on cpu. Replicates the byte-reduction model at mechanism level using hardware control.
