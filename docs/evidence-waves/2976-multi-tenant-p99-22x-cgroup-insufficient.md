# Wave: entry 2976 (2026-12-26)

## 2976. co-located memcached p99 latency degrades 22x and batch completion times 3-5x under multi-tenancy: hardware contention is not the sole cause — cgroup isolation does not prevent performance interference — measurement — https://doi.org/10.1145/3472883.3486997

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The isolation-illusion quantified: resource isolation through cgroups does not produce qos isolation — neighbors degrade tail latency orders of magnitude even when cpu and memory limits are respected. Shared-host inference serving inherits tail latency from neighbors no configuration can prevent. Dedicated hardware for latency-sensitive inference is not paranoia but measurement.
