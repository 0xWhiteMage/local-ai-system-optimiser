# Wave: entry 2840 (2026-12-26)

## 2840. llama.cpp default thread count on hybrid intel costs up to 48 percent decode under load: e-cores land on the critical path barrier and every p-core waits — decode peaks at p-core count then degrades — full sweep measurement — https://inboxpraveen.github.io/blogs/blog-1.html

- Grade: B+ (controlled measurement)
- Bucket: cpu-inference. The hybrid-topology trap quantified: decode work-splitting synchronizes at thread granularity, so one slow e-core stalls all fast cores — the default core-count thread count is wrong by design on hybrid chips. Cost varies a few percent to half depending on machine load. The general law: thread count should match the slowest-homogeneous-core count, not the total.
