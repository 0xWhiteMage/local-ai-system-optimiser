# Wave: entry 1472 (2026-12-24)

## 1472. removing application-level caching sped up moe streaming inference 38 percent: the metal lru cache forced memory-compressor thrashing — flash-moe measurement — https://raw.githubusercontent.com/danveloper/flash-moe/main/paper/flash_moe.pdf
- Grade: B+ (documented implementation measurement, novel system)
- Bucket: apple-silicon. Counterintuitive caching inversion on Apple Silicon: a 9.8GB application-level expert cache FASTER when REMOVED — 38% speedup — because GPU-visible shared memory forced the hardware memory compressor into thrashing. The macOS unified buffer cache manages pressure better than application caching that fights the compressor. OS-level memory behavior defeats user-space intuition: the compressor is a stakeholder in every large allocation.
