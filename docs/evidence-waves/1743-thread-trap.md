# Wave: entry 1743 (2026-12-24)

## 1743. hybrid-cpu thread trap measured with sweep: decode flat at 6-8 p-core threads then degrades every added thread — 23 percent slower at the default of 16, 54 percent at 24, and 48 percent slower under real working load — llama.cpp knob-by-knob measurement — https://inboxpraveen.github.io/blogs/blog-1.html
- Grade: A- (careful single-operator measurement with variance quantification)
- Bucket: hybrid-cpu. Direct corroboration of the libgomp/hybrid advisory from the thread-count side: the barrier-synchronisation mechanism quantified — every matrix multiply waits for the slowest slice, and thread nine onward lands on E-cores. The honest cost range is 'a few percent to half, worse when the machine is busier' — exactly the variance pattern that makes one-shot benchmarks lie. Default thread count is a silent throughput tax on hybrid parts.
