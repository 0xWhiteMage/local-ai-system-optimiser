# Wave: entry 3771 (2026-12-26)

## 3771. tensorflow latest-gpu silently falls back to cpu execution with exit code zero making gpu failure invisible in ci: compatibility failures hide as successful slow runs — measurement — https://doi.org/10.5281/zenodo.22181845

- Grade: B+ (systematic measurement)
- Bucket: driver. Direct evidence bearing on driver management: compatibility failure modes include silent cpu fallback undetectable without explicit verification — driver updates can regress inference invisibly while appearing healthy. The nvidia cuda image matrix exploded from 35 to 226 tags per minor version amplifying mismatch probability. Driver pinning and verification matter more than driver recency. Experimental placement confirmed correct.
