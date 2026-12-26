# Wave: entry 3964 (2026-12-26)

## 3964. an idle vcpu executing mwait can raise colocated tail latency up to 3x because the hypervisor cannot observe the idleness: idle behavior is a contention decision at hyperscale — measurement — https://www.usenix.org/system/files/osdi26-wang-yun.pdf

- Grade: A (osdi hyperscale production measurement)
- Bucket: linux-cpu. The idle-visibility problem quantified at 3.2 million cpus: hardware idle transitions that hide from the scheduler convert idle time into contention — power-saving idle states interact with virtualization scheduling. Idle management is latency infrastructure. Fixing idle visibility added 600k vcpus of capacity.
