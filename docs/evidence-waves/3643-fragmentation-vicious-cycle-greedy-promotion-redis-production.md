# Wave: entry 3643 (2026-12-26)

## 3643. greedy hugepage promotion creates a vicious cycle where increasing fragmentation raises fault latency which triggers compaction which worsens fragmentation: redis measurements show fmfi reaching 1 triggering continuous compaction — measurement — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fragmentation feedback loop mechanized: promotion consumes contiguity which fragments remaining memory which increases promotion cost — the technique degrades its own precondition. Once fmfi hits 1 compaction runs continuously adding the stall cost on top. Validates the fragmentation irreparability findings.
