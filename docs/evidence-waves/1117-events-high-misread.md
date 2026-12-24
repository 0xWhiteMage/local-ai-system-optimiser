# Wave: entry 1117 (2026-12-24)

## 1117. memory.events.high increments can reflect clean-cache reclaim, not pressure — omniroute production incident — https://github.com/cheaper-inference/OmniRoute/pull/18733
- Grade: A- (production incident with merged fix and measurements)
- Bucket: cgroup-memory. OmniRoute returned global 503s during SQLite cleanup when memory.current neared MemoryHigh — but 840-1009 MiB of the charge was file cache and cgroup PSI was only 0.09-0.36% — memory.events.high is not a pressure signal. Critical measurement-hygiene evidence for anyone monitoring cgroup memory.
