# Wave: entry 1501 (2026-12-24)

## 1501. a single 5mb write spikes concurrent read latency from 200 microseconds to 25-80 milliseconds on ssds: writeback bursts starve reads regardless of io scheduler — kernel storage analysis — https://lkml.indiana.edu/0910.3/02339.html
- Grade: B+ (documented measurement on kernel mailing list, reproduced across vendors)
- Bucket: io-path. Write interference is severe and structural: one 5MB buffered write causes 100-400x read-latency spikes 30 seconds later when writeback fires — independent of I/O scheduler choice. Buffered-write latency is deferred not eliminated: the writeback burst arrives as a convoy. Model-loading IO competes with writeback exactly this way.
