# Wave: entry 2847 (2026-12-26)

## 2847. facebook oomd production setup: the oom killer daemon must run in a protected cgroup with memorymin or it dies in the pressure it monitors — hostcritical slice pattern — vendor documentation — https://github.com/facebookincubator/oomd/blob/main/docs/production_setup.md

- Grade: A (vendor production documentation)
- Bucket: linux-memory. The meta-requirement documented: the memory-pressure responder must be memory-protected or it becomes a victim of the condition it manages — observability infrastructure needs resource guarantees before the workloads it watches. Applies directly to any monitoring on inference hosts: the doctor, the metrics pipeline, and the responder must be in the protection slice before pressure arrives.
