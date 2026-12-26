# Wave: entry 3005 (2026-12-26)

## 3005. raising iogpu wired_limit_mb made kernel panics worse not better: the metal budget is a performance threshold not a hard wall so nothing refuses allocation politely — documented incident with three panics — https://www.kartit.net/blog/qwen38-27b-24gb-macbook/

- Grade: B+ (documented incident with reproduction)
- Bucket: apple-silicon. The sysctl-fix backfire documented: overriding the wired limit removes the last soft protection, converting performance degradation into kernel panics — the undocumented knob amplifies the failure it was meant to fix. Strong validation of the macgpu design staying within the recommended working set: apple's number is load-bearing. Guides comparing gguf file size to total ram are arithmetic against a number the gpu never sees.
