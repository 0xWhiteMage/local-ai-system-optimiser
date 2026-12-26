# Wave: entry 3609 (2026-12-26)

## 3609. sparse distribution of unmovable pages creates more hybrid pageblocks than concentrated pollution making fragmentation worse and compaction more expensive for the same amount of unmovable memory — measurement — https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The pollution-distribution effect mechanized: a single unmovable page contaminates an entire pageblock so dispersal determines damage — kernel allocation placement decisions made early determine fragmentation outcomes later. Compaction cost scales with migration volume which scales with hybrid-block count. Fragmentation is a placement problem not a quantity problem.
