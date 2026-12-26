# Wave: entry 2897 (2026-12-26)

## 2897. the metal recommended working set limit is soft: inference stays stable at 83 tok/s with 15 gib resident on a 16gb mac — 126.7 percent of the recommendation — no thrashing observed, but a single-allocation 8gb wall exists — measured boundary probing — https://blog.lynxflow.co/en/posts/real-memory-boundaries-of-ollama-on-16g-mac-mini-the-misunderstood-11-84g-limit/

- Grade: B+ (controlled boundary measurement)
- Bucket: apple-memory. The apple memory boundary structure clarified: the recommended working set is advisory — the system tolerates overshoot for some workloads — yet a hard single-allocation wall exists elsewhere and kernel panics document the catastrophic end (entries 1884-1885, 1992-1993). The safe operating region is real but wider than the recommendation; the failure mode past the true cliff is kernel panic, not slowdown. Headroom management stays correct precisely because the cliff edge is unmarked and fatal.
