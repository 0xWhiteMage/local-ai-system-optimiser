# Wave: entry 4490 (2026-12-26)

## 4490. swappiness recovers none of the memory loss across its entire 0-200 range on mglru kernels because the aging gate sits upstream making the canonical knob flat and disconnected — production measurement — https://doi.org/10.1145/3828523.3857058

- Grade: A (production measurement, SIGOPS)
- Bucket: linux-memory. The swappiness verdict final: the knob is documented as void on mglru by production measurement making all swappiness tuning guidance obsolete on modern kernels — swappiness is dead. Flat 0-200. Mglru bypasses.
