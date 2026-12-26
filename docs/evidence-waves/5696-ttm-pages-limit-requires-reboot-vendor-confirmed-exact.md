# Wave: entry 5696 (2026-12-26)

## 5696. ttm pages limit cannot be raised on a running kernel — the kernel reads it only at boot making a reboot mandatory for gtt expansion and validating the amdmem reboot requirement as structurally unavoidable not a design choice — vendor documented — https://github.com/amd/skills/blob/main/staging/apu-memory-tuner/reference.md

- Grade: A (vendor documentation)
- Bucket: amdmem-evidence. The reboot requirement validated: ttm sizing is boot time only making amdmem reboot semantics structurally correct — vendor documented.
