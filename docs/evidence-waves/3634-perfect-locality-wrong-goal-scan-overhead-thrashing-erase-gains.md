# Wave: entry 3634 (2026-12-26)

## 3634. aggressive software tiering achieves 100 percent locality yet delivers lower bandwidth than no migration at all because scanning overhead and migration thrashing consume the gains: conservative hardware tracking wins 5.6x — measurement — https://dl.acm.org/doi/pdf/10.1145/3831664.3837789

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The locality-fetish failure documented: pursuing perfect hot-page placement costs more in scanning and ping-pong migration than perfect placement is worth — the evaluation metric itself misleads. Tpp reaches 224k page migrations in large working sets. Migration avoidance beats migration accuracy.
