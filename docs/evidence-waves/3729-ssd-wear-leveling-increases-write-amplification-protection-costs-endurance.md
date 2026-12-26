# Wave: entry 3729 (2026-12-26)

## 3729. ssd wear leveling increases write amplification because aggressive leveling performs extra writes: the protection mechanism itself consumes the endurance it protects — measurement — https://doi.org/10.1145/3538643.3539750

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The wear-leveling paradox documented: uniform wear requires non-uniform work so leveling trades total endurance for evenness — write amplification from leveling reduces drive lifetime while distributing it. Swap-on-ssd endurance concerns are amplified by controller behavior invisible to the os. Storage protection mechanisms have self-costs.
