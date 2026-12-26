# Wave: entry 4182 (2026-12-26)

## 4182. non-scalable host overheads grow faster than forward computation as batch increases because the system is memory-bound: inference scaling is constrained by memory-caused overhead growth not compute — measurement — https://arxiv.org/html/2606.01927v1

- Grade: A- (production measurement)
- Bucket: serving. The scaling constraint mechanism documented: host-side overheads dominate under load because memory-boundedness prevents compute from absorbing them making scaling efficiency a memory-architecture problem — inference does not scale because memory does not scale. Overheads grow superlinearly. Memory is the scaling constraint.
