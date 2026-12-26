# Wave: entry 4666 (2026-12-26)

## 4666. autonuma thread placement conflicts with the kernel cpu load balancer causing ping-pong migrations with load-balancer migrations increasing beyond autonuma own migrations making the two systems fight — measurement — https://doi.org/10.1109/access.2021.3069991

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The autonuma conflict mechanism: independent thread-placement systems undo each others decisions continuously making migration volume a coordination failure not a locality strategy — systems fight. ping-pong. numa read-only validated.
