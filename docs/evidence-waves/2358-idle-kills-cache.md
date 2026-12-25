# Wave: entry 2358 (2026-12-25)

## 2358. cache reuse collapses after long user-idle gaps: tool gaps median 1.8s preserve hits while user idle destroys them — production measurement — https://data.freeinference.org/pdf/paper/from-requests-to-sessions.pdf
- Grade: A- (production measurement)
- Bucket: serving-config. The temporal structure of cache value: machine-paced workflows (tool loops) hit reliably; human-paced ones decay. Agentic workloads are cache-friendly by structure — interactive chat is not. Serving configuration should differ by workload pacing: another dimension of the workload-dependence pattern.
