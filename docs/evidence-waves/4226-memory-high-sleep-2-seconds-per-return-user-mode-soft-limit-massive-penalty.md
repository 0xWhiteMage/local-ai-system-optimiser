# Wave: entry 4226 (2026-12-26)

## 4226. crossing memory.high causes a sleep of up to 2 seconds per return to user mode: soft memory limit throttling is a massive latency penalty not a gentle slowdown — measurement — https://korur.com/en/insights/cgroup-v2-memory-oom

- Grade: B+ (kernel mechanism documentation)
- Bucket: linux-memory. The memory.high penalty quantified: soft limits impose 2-second sleeps making memory.high a severe latency source not a gentle throttle — soft limits are hard penalties. The throttle is a wall. Latency is catastrophic.
