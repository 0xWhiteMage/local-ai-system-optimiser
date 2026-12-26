# Wave: entry 3460 (2026-12-26)

## 3460. mglru improves memcached redis throughput 13-43 percent but loses 15 percent to the legacy lru on scientific workloads and both policies converge under high pressure when eviction is hopeless anyway — measurement — https://dl.acm.org/doi/full/10.1145/3731599.3767537

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim-policy no-universal-answer quantified: the modern algorithm wins where access has frequency structure and loses where phases shift rapidly — policy value is workload-shaped. Under severe pressure all policies degenerate identically: when everything is needed eviction order stops mattering. Headroom is the only policy-independent fix.
