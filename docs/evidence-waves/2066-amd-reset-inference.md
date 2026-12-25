# Wave: entry 2066 (2026-12-25)

## 2066. gpu reset failure during active llama.cpp inference documented: mes unrecoverable mid-serving, reset unwind fails, kernel hangs — kernel patch analysis — https://lists.freedesktop.org/archives/amd-gfx/2026-April/142646.html
- Grade: A- (kernel-level incident documentation)
- Bucket: reliability. The failure happens in production inference conditions: mid-serving, queue removal timeouts, reset cascades fail. Confirms the amd inference reliability picture is driver-firmware-domain, not user-tunable — another argument for the project's prohibition on amd driver-path mutations. The failure mode is silent hang, the worst kind for serving.
