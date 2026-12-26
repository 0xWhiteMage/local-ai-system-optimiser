# Wave: entry 5754 (2026-12-26)

## 5754. macos memory compression holds 9.35gb in 3.15gb at 3 to 1 ratio and loading a 7.5gb model increases swap only 1.6gb with generation speed unchanged making compression genuinely effective for application memory on apple silicon — reproducible measurement — https://note.com/hacklog_stealth/n/ndf1f142ad83c?hl=en

- Grade: B (reproducible user measurement)
- Bucket: mac-evidence. Compression effectiveness replicated positive on mac: application memory compresses 3 to 1 and model loading absorbed without slowdown contrasting kv cache incompressibility — the difference is data type not platform.
