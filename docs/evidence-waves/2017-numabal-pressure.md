# Wave: entry 2017 (2026-12-25)

## 2017. numa balancing performs worse than default linux when the local node is low on memory: throughput drops 17.2 percent — promotion stalls while scanning continues — production-setup measurement — https://arxiv.org/abs/2206.02878
- Grade: A (peer-reviewed measurement on production configurations)
- Bucket: numa. Another replication of the autonuma-harm evidence with a new mechanism detail: under memory pressure the balancing machinery keeps paying its scanning cost while being unable to act — pure overhead exactly when the system can least afford it. The harm is pressure-dependent: idle-headed systems see modest effects, pressured systems see worst-case. Inference hosts run pressured by design — the worst case is the normal case.
