# Wave: entry 5744 (2026-12-26)

## 5744. gb10 cpu reads of unified memory achieve only 7.6 gb s versus 161 gb s for gpu reads with concurrent access totaling 163 gb s confirming both the zero sum memory pool and a twenty fold cpu gpu access asymmetry — direct ptx measurement — https://forums.developer.nvidia.com/t/gb10-hardware-baseline-first-direct-measurements-and-findings/367851

- Grade: B+ (controlled measurement, direct PTX)
- Bucket: gb10-evidence. The cpu access asymmetry exact: cpu reads are twenty fold slower than gpu reads of the same memory making cpu side processing of model data structurally crippled on gb10 — measured inline ptx.
