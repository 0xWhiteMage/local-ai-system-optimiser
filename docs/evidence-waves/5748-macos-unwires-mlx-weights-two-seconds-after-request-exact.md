# Wave: entry 5748 (2026-12-26)

## 5748. macos releases wired mlx model weights two seconds after each request even with keep alive infinite — weights become pageable and the next request pays the page in cost making wired residency non persistent across idle periods — reproducible measurement — https://github.com/ollama/ollama/issues/18744

- Grade: B+ (controlled measurement)
- Bucket: mac-evidence. The wiring persistence failure: macos wired memory does not survive idle periods making model warm residency impossible to guarantee through wiring alone — direct macgpu design constraint measured.
