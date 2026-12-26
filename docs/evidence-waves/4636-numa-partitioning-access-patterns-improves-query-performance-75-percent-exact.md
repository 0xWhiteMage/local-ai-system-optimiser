# Wave: entry 4636 (2026-12-26)

## 4636. partitioning database memory according to access patterns improves query performance by as much as 75 percent with worker thread grouping reducing thread migrations 99.95 percent and cache misses 33 percent — measurement — https://btw-2013.de/proceedings/Experimental%20Evaluation%20of%20NUMA%20Effects%20on%20Database%20Management%20Systems.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The numa partitioning payoff quantified: application-level knowledge of access patterns beats any os-level heuristic because the kernel cannot know data partitioning semantics — 75 percent improvement. Application-owned. Knowledge-driven.
