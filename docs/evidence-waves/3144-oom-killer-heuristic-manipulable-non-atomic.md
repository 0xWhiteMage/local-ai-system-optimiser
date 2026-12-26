# Wave: entry 3144 (2026-12-26)

## 3144. the linux oom killer victim selection is non-atomic and gameable: the badness heuristic can be manipulated to kill critical processes while sparing attackers — security analysis — https://re.public.polimi.it/retrieve/6acfc6f0-01e2-4cdb-8fc2-1d2f973b746b/Linux_hurts_itself_in_its_confusion__Out_of_Memory_Killer-1.pdf

- Grade: A- (peer-reviewed security analysis)
- Bucket: linux-memory. The oom mechanism's structural weakness documented: victim selection races with allocation state — by the time the chosen victim dies the memory landscape has changed. Production operators already workaround with oom_score_adj but even minimum scores do not guarantee protection because badness scales with footprint. Memory management design must not rely on oom behavior being predictable.
