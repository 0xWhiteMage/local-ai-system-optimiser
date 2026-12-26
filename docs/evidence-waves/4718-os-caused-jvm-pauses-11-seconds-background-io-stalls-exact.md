# Wave: entry 4718 (2026-12-26)

## 4718. production jvm applications experience stop-the-world pauses exceeding 11 seconds from background io activity alone with a mere 4gb heap because os-level writeback stalls freeze everything — production investigation — https://www.jsoftware.us/vol11/200-JSW15132.pdf

- Grade: B+ (production investigation)
- Bucket: linux-memory. The os-caused application stall: background writeback creates multi-second global stalls independent of application memory usage validating dirty-page management as latency-critical — 11s pause. io-induced. os-owned.
