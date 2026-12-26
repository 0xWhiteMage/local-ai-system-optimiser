# Wave: entry 5944 (2026-12-26)

## 5944. documented implementation detail finds the gpu wired limit sysctl changing name and units across macos versions from debug dot iogpu dot wired_limit on ventura to iogpu dot wired_limit_mb on sonoma with the default ratio varying 66 to 75 percent by system memory making version detection required for correct implementation — reproducible documentation — https://pixelesque.net/other/snippets/macos/changing-mac-unified-memory-gpu-limit/

- Grade: B (reproducible documentation)
- Bucket: mac-evidence. Macgpu implementation hazard documented: sysctl name and units are version dependent making naive implementation fragile across macos versions — implementation evidence for correct detection.
