# Wave: entry 1876 (2026-12-25)

## 1876. decode clusters near 4 flop/byte on all systems while prefill reaches 200-800 — measured roofline across jetson thor, a100, h200 with sustained-not-spec ceilings — cross-hardware characterization — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost249s2-file3.pdf
- Grade: A- (systematic measurement)
- Bucket: hardware-reality. The arithmetic-intensity universality quantified: decode is memory-bound on every gpu class at roughly the same intensity, but whether prefill is compute-bound depends on the ridge point — jetson's high ridge means prefill stays memory-bound too, so desktop-class hardware has different phase physics than datacenter. Sustained ceilings measured well below vendor spec: spec-sheet calculations mislead ridge analysis.
