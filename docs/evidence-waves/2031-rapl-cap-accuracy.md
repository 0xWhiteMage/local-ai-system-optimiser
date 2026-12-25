# Wave: entry 2031 (2026-12-25)

## 2031. rapl power capping accuracy varies by architecture generation: error only computable where the cap actually binds — cross-cluster validation — https://perso.ens-lyon.fr/laurent.lefevre/pdf/ICA3PP2024_Ostapenco_Lefevre.pdf
- Grade: A- (controlled cross-cluster validation)
- Bucket: measurement. The cpu-side mirror of the gpu power-cap evidence: caps have operating regions where they bind and regions where they don't, and accuracy assessment is meaningless outside the binding region. Power management evaluation must first establish whether the mechanism engages at all — most real-world cap configurations never bind, making their "savings" illusory. Matches the illusory-cap decode evidence.
