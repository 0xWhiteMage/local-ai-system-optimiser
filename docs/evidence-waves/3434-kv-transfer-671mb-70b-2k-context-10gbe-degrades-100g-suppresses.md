# Wave: entry 3434 (2026-12-26)

## 3434. a 70b model at 2048-token context transfers 671mb of kv taking 537 milliseconds over 10gbe versus 1.1 over nvlink: 100gbps or higher is required to suppress disaggregation degradation — measurement — https://doi.org/10.51483/ijaiml.2970

- Grade: B+ (controlled measurement)
- Bucket: tensor-parallelism. The disaggregation bandwidth floor quantified: commodity datacenter networking is two orders below what phase-splitting needs at scale — 10gbe is a non-starter for 70b-class transfer. Confirms the rtt-bound kv finding with absolute numbers. Disaggregation is a fabric decision before an architecture decision.
