# Wave: entry 3919 (2026-12-26)

## 3919. the default linux menu idle governor saves power but sacrifices tail latency making it inappropriate for latency-sensitive applications: idle-state prediction error costs response time — measurement — https://doi.org/10.1145/3343737.3343740

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-cpu. The cstate negative evidence class: menu mispredicts idle duration causing deep-state entry with expensive exits on latency-critical paths — idle power management and tail latency are in direct tension. Power saving defaults cost responsiveness. Idle policy is a latency decision. Confirms linuxpower experimental posture.
