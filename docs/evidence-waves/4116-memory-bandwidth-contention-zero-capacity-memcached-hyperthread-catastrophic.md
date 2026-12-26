# Wave: entry 4116 (2026-12-26)

## 4116. memory bandwidth contention leaves memcached at 0 percent sustainable load and hyperthread sharing is catastrophic for most latency-critical services: resource sensitivity is workload-specific and severe — measurement — https://people.csail.mit.edu/delimitrou/papers/2019.asplos.parties.pdf

- Grade: A+ (asplos peer-reviewed)
- Bucket: linux-memory. The interference sensitivity matrix quantified across production services: memory bandwidth contention can reduce sustainable capacity to zero for memory-intensive services while hyperthread sharing is universally destructive — resource isolation requirements are workload-specific and binary. Some interference is total. Isolation needs are service-typed.
