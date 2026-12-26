# Wave: entry 4921 (2026-12-26)

## 4921. php-fpm workers spend cumulative 14.82 seconds suspended in try_to_free_pages over 10 seconds with individual requests delayed up to 32 milliseconds per allocation making direct reclaim a throughput destroyer — production measurement — https://nextgen.pk/blog/debugging-systemd-cgroup-v2-memory-pressure-stalls-psi-php-fpm-mariadb

- Grade: B (production debugging measurement)
- Bucket: linux-memory. The direct reclaim application tax: synchronous reclaim stalls applications 32ms per allocation making memory headroom the only protection — synchronous death. headroom mandatory.
