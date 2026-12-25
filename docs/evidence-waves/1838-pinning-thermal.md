# Wave: entry 1838 (2026-12-25)

## 1838. pinning everything to one p-core backfires thermally: concentration raises core temperature enough to trigger throttling and degrade performance below the unpinned baseline — hybrid pinning measurement — https://doi.org/10.5753/sscad.2025.16763
- Grade: A- (controlled measurement)
- Bucket: scheduling. The counterweight to pinning advice: affinity helps spread across p-cores but concentrating on one core creates a thermal hotspot that throttles below baseline. And os-default placement has variance up to 82x — pinning's real value is stability not mean speed. The pinning answer is specific: set-level affinity to p-cores, not per-thread pinning to single cores.
