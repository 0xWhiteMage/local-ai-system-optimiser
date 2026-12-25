# Wave: entry 2486 (2026-12-25)

## 2486. nps0 cross socket interleaving explicitly not recommended by amd: vendor guidance against maximum interleave — vendor documentation — https://docs.amd.com/api/khub/documents/k8tanL56tO_1UTjGPZv~sQ/content
- Grade: A (vendor documentation)
- Bucket: numa. The interleave-everything intuition formally rejected by the vendor: maximum interleaving is an anti-pattern per amd. The bandwidth-versus-locality tradeoff has a vendor-endorsed shape: locality-first with workload-appropriate partitioning. Interconnect congestion evidence connects: spreading memory access widely costs more than locality saves in most workloads.
