# Wave: entry 2837 (2026-12-26)

## 2837. kernel developers debate fragmentation measurement: fragmentation is a two-dimensional problem no single number can describe — psi is a ballpark at best — cannot improve what cannot be measured — kernel summit documentation — https://lwn.net/Articles/974943/

- Grade: A- (kernel community documentation)
- Bucket: linux-memory. The measurement-theory debate at the kernel level: fragmentation resists scalar quantification because order and locality are independent dimensions — every single-number fragmentation metric hides the distribution that matters. The compaction-stall detection shipped in the doctor measures consequences (stalls, failures) rather than the fragmentation state itself — exactly the pragmatic measurement the kernel developers converged on.
