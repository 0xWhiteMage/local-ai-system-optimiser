# Wave: entry 1190 (2026-12-24)

## 1190. rapl is an average power cap not a hard cap: cpu can exceed the limit instantaneously — ICA3PP exploration — https://perso.ens-lyon.fr/laurent.lefevre/pdf/ICA3PP2024_Ostapenco_Lefevre.pdf
- Grade: A (peer-reviewed, direct RAPL behavior measurement)
- Bucket: power-capping. Measured RAPL behavior: the CPU can exceed the power limit because RAPL maintains average power rather than enforcing a hard cap — matching the instantaneous-vs-average finding for GPU power caps (entry 1095). Power-capping mechanisms across vendors share the averaging caveat: instantaneous transients pass through.
