# Wave: entry 3849 (2026-12-26)

## 3849. dirty page writeback throttling blocks all writing applications host-wide once the dirty limit is reached making writes effectively synchronous: pause times reach multiple seconds — measurement — https://www.usenix.org/legacy/event/fast08/tech/full_papers/batsakis/batsakis_html/

- Grade: A- (fast measurement)
- Bucket: linux-memory. The dirty-throttle mechanism quantified: memory pressure for dirty pages is a host-wide condition not a per-process one — one heavy writer can stall all writers including innocent processes. Buffered io performance is hostage to the global dirty ratio. Write-heavy phases of model management inherit stalls they did not cause.
