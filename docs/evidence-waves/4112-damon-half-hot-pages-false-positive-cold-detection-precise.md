# Wave: entry 4112 (2026-12-26)

## 4112. damon hot page detection has 50 percent false positive rate while cold detection is precise: tiering migration decisions based on hotness are wrong half the time — measurement — https://pasalabs.org/papers/2024/Eurosys24_M3_Camera_Ready.pdf

- Grade: A+ (eurosys peer-reviewed)
- Bucket: linux-memory. The damon accuracy asymmetry quantified: hot page identification is unreliable while cold identification is exact meaning tiering systems should trust coldness signals and distrust hotness signals — memory profiling has asymmetric reliability. Cold is knowable hot is guessed. Tiering quality is profiling-limited.
