# Wave: entry 3291 (2026-12-26)

## 3291. linux writeback cache lock-ups produce seconds-long pauses interleaved with zero throttling once dirty pages cross the background threshold: the throttle mechanism itself creates the stall pattern — measurement — https://hdl.handle.net/2117/329616

- Grade: B+ (kernel measurement)
- Bucket: linux-io. The dirty-writeback stall mechanism documented: page-cache writeback is not smooth background work — it is a threshold-triggered stall machine that halts writers for seconds. Inference hosts writing checkpoints or logs inherit this behavior. Dirty-page accounting means heavy io phases can stall unrelated writers: the throttle punishes bystanders along with offenders.
