# Wave: entry 2891 (2026-12-26)

## 2891. cppc exposes an abstract unitless performance scale not tied to specific frequency: os communicates hints not frequencies, hardware decides — kernel documentation — https://docs.kernel.org/admin-guide/pm/amd-pstate.html

- Grade: A (kernel documentation)
- Bucket: linux-cpu. The modern frequency-control architecture documented: software no longer selects frequencies — it communicates abstract performance hints and the hardware decides. Governor tuning intuitions from the acpi p-state era do not transfer: the os is one layer removed from the actual decision. Cpu frequency behavior is hardware-os negotiation, which is why no static configuration fully controls it.
