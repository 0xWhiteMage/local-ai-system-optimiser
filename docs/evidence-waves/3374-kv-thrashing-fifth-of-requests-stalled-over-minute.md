# Wave: entry 3374 (2026-12-26)

## 3374. existing serving systems leave more than a fifth of requests stalled over a minute in kv thrashing: preempted requests repeatedly lose and recover state while producing little output — measurement — https://arxiv.org/pdf/2611.20106

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The preemption-thrashing mechanism named and measured: memory pressure creates a preemption cycle where recovery costs consume the capacity that forced preemption — a self-sustaining stall. Snapshot-based recovery with bounded waits halves p99 tpot. Connects to the metastability evidence: serving systems have multiple self-reinforcing failure modes around kv memory.
