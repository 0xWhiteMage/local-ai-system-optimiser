# Wave: entry 4247 (2026-12-26)

## 4247. memory.high never invokes the oom killer and only throttles via sleep and reclaim: soft memory limits cannot kill processes making memory.high a throttle not a safety mechanism — measurement — https://devops-daily.com/posts/cgroup-v2-memory-high-vs-memory-max-measured

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The memory.high mechanism clarified: soft limits throttle but never kill making memory.high unsuitable as a memory safety mechanism — memory.high is not a limit. It is a throttle. Processes survive.
