# Wave: entry 1983 (2026-12-25)

## 1983. benchmark ordering effects are real and must be randomized: fixed-order measurement distributions differ significantly from random-order — non-parametric testing required — usenix atc methodology — https://www.usenix.org/system/files/atc23-duplyakin.pdf
- Grade: A (peer-reviewed methodology)
- Bucket: measurement. Methodology hard evidence for the interleaving design: execution order itself changes measured distributions — thermal drift, cache state, fragmentation history all order-confound sequential a/b comparison. The correct test is random order interleaving with distribution comparison, exactly what the project documents. Also confirmed: performance distributions are rarely normal, so parametric significance tests mislead — non-parametric comparison is required. Practitioner benchmark reports that ignore ordering are weak evidence regardless of repetition count.
