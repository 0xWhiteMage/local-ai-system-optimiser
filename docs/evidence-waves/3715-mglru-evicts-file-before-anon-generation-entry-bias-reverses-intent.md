# Wave: entry 3715 (2026-12-26)

## 3715. mglru places faulted anonymous pages in the youngest generation and read-in file pages near the oldest so reclaim evicts file first: the generation-entry mechanism inverts the intended preference — measurement — https://doi.org/10.1145/3828523.3857058

- Grade: A- (production-scale kernel measurement)
- Bucket: linux-memory. The generation-entry inversion mechanized: because file pages are 90 percent clean and reclaim 10x faster the system needs them as the cheap-reclaim pool yet mglru structurally sacrifices exactly those pages — anonymous pages faulted into the youngest generation are shielded. Protects backgrounded app memory while sacrificing executable code. Design intent inverted by mechanism.
