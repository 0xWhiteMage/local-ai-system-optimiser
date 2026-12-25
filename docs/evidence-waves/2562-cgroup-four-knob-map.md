# Wave: entry 2562 (2026-12-25)

## 2562. cgroup v2 memory enforcement differs across four knobs at different kernel points: max kills, high throttles, low shields best effort, min shields hard — analysis against linux 7.2 — https://korur.com/en/insights/cgroup-v2-memory-oom
- Grade: B+ (kernel-source analysis)
- Bucket: containers. The complete semantics map: protection knobs interact with limit knobs — memory min protection is ignored when the cgroup's own limit triggers reclaim. Container memory configuration is a four dimensional policy and most deployments only set one knob. Hierarchical enforcement means parent limits silently constrain children — validating the project's ancestor cap walking.
