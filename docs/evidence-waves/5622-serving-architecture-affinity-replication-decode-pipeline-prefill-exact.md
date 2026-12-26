# Wave: entry 5622 (2026-12-26)

## 5622. four independent replicas achieve lowest latency for short chat and decode heavy workloads while pipeline parallelism cuts 32k ttft 58 to 59 percent but static tensor parallel split collapses at high prefill load making decomposition workload architecture affinity dependent not monotonic — controlled measurement 150 audited conditions — https://arxiv.org/html/2611.29104

- Grade: B+ (controlled measurement)
- Bucket: serving-evidence. The architecture affinity verdict: no serving decomposition is universally optimal — replication wins decode heavy traffic while pipeline wins prefill heavy making architecture selection workload dependent — measured.
