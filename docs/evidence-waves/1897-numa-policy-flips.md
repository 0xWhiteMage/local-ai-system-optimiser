# Wave: entry 1897 (2026-12-25)

## 1897. first-touch versus interleave is congestion-versus-latency: remote memory costs at most 20 percent in isolation but congestion under full threading flips which policy wins per application — numa traffic analysis — https://people.ece.ubc.ca/~sasha/papers/asplos284-dashti.pdf
- Grade: A (asplos measurement)
- Bucket: numa. Why numa placement advice contradicts itself across sources: the wire-delay penalty is modest (20% worst case) but congestion effects dominate at scale, and congestion depends on the whole-system traffic pattern — so the better policy flips per application and per co-running load. First-touch wins for locality-bound workloads, interleave for bandwidth-saturating ones. No static default is right.
