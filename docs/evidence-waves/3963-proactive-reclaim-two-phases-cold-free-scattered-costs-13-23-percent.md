# Wave: entry 3963 (2026-12-26)

## 3963. proactive reclaim has two phases: cold pages reclaim nearly free but once exhausted scattered hot objects cost 13-23 percent interval slowdown: reclaim value depends on object-page layout — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The reclaim phasing documented: memory savings are cheap until cold pages run out then further reclaim taxes the hot working set through fragmentation of hotness across pages — reclamation has a layout-dependent stopping point. Proactive reclaim is beneficial only to the cold-memory boundary. Hotness distribution determines reclaim economics.
