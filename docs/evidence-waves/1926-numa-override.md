# Wave: entry 1926 (2026-12-25)

## 1926. llama.cpp numa affinity silently overwrites numactl masks: correct ccd-strided sharding nearly triples decode (13.8-18.9 to 49-53 tok/s) on dual epyc — the silent override leaves whole ccds idle — operator measured bug report — https://github.com/ikawrakow/ik_llama.cpp/issues/3171
- Grade: A- (controlled measurement with workaround validation)
- Bucket: numa. Thread placement on multi-ccd hardware is worth 3x decode — but the engine's own numa logic silently discards the operator's affinity mask, so the standard tuning advice fails silently. The measurement protocol (checking cpus_allowed_list per thread) is the only way to know placement actually happened. Another instance of tuning-knob-theater: the knob exists, the mechanism overrides it, nothing reports the difference. Validates read-only verification over blind mutation.
