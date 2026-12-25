# Wave: entry 2453 (2026-12-25)

## 2453. non polling io apis perform within 81-95 kiops of each other: api choice matters less than polling decision — measurement — https://doi.org/10.1145/3578353.3589545
- Grade: B+ (measurement)
- Bucket: io-storage. The api-choice compression: without polling, all modern storage apis perform similarly — the difference is the polling tradeoff, not the api. Performance folk wisdom about api selection is mostly wrong: the binary polling decision dominates the api choice. Measurement over intuition replication in storage.
