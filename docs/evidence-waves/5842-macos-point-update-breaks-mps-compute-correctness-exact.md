# Wave: entry 5842 (2026-12-26)

## 5842. macos 26.2 broke conv1d computation correctness in pytorch metal performance shaders requiring engine level error handling making os point updates a correctness risk on apple silicon not just a performance one — upstream pytorch documentation — https://github.com/pytorch/pytorch/pull/208149

- Grade: B+ (upstream documentation)
- Bucket: mac-evidence. Os update correctness risk replicated on mac: point updates break compute shapes silently making version sensitive testing necessary — cross platform update risk pattern confirmed.
