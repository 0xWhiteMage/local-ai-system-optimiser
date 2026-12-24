# Wave: entry 1610 (2026-12-24)

## 1610. strix halo carveout direction measured: dropping bios carveout from 96 gib to 512 mb raised usable gpu memory to 124 gib and improved production prefill 19-94 percent — windows advice inverted on linux — community measurement — https://github.com/dinesh-se/strix-halo-llm-stack
- Grade: B+ (measured operator evidence)
- Bucket: amd-memory. Cross-system corroboration of the amdmem design: small BIOS carveout + GTT/TTM mapping beats large carveout on Linux, with production prefill improving 19-94% after the correction. The large-carveout advice is a Windows constraint wrongly transplanted — GTT reaches unified memory regardless. A second independent operator measurement strengthening the case for amdmem's recommended opt-in tier.
