# Wave: entry 4201 (2026-12-26)

## 4201. compaction cost varies with page mapcount not just occupancy: two pageblocks with identical occupancy can differ in cost as much as blocks several-fold apart in occupancy making evacuation cost ranking require mapping information — measurement — https://arxiv.org/abs/2612.26051

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The compaction cost structure documented: evacuation cost depends on how many times pages are mapped not just how many pages exist making occupancy-only cost estimation wrong — compaction cost is mapping-dependent. Occupancy is insufficient. Mapcount matters equally.
