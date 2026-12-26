# Wave: entry 3800 (2026-12-26)

## 3800. sm utilization misleads during decode because hopper matrix operations execute in fixed 64-row fragments that small-batch decode cannot fill: high utilization coexists with mostly-empty computation — measurement — https://arxiv.org/abs/2609.12923

- Grade: B+ (controlled measurement)
- Bucket: measurement. The utilization-counter mechanism documented: the scalar counter collapses different mechanisms into one number with decode looking compute-saturated while doing little useful work — nominally similar metrics use different denominators so cross-metric comparisons are invalid. Gpu utilization is a pipeline-activity proxy not a work proxy. Utilization-based decisions are unsound.
