# Wave: entry 2890 (2026-12-26)

## 2890. kernel cpufreq documentation: natural tradeoff between capacity and power — some situations demand highest p-state always, others make maintaining it wasteful or thermally impossible — vendor documentation — https://cdn.kernel.org/doc/html/latest/admin-guide/pm/cpufreq.html

- Grade: A (kernel documentation)
- Bucket: linux-cpu. The vendor frames frequency scaling as situational from the first paragraph: the kernel documentation itself says the correct p-state depends on the situation — including whether maximum is even physically sustainable. Governor selection guidance begins with there-is-no-universal-answer. The documentation contradicts any fixed-governor universal advice by design.
