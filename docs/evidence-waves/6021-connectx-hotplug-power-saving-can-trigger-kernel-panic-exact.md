# Wave: entry 6021 (2026-12-26)

## 6021. documented kernel bug finds nvidia connectx hotplug power management freeing pci device structures while the force loaded mstflint module caches stale pointers making the next ioctl a use after free kernel panic on every stock dgx spark — documented kernel bug — https://github.com/Mellanox/mstflint/issues/1786

- Grade: B+ (documented kernel bug)
- Bucket: gb10-evidence. Connectx power mechanism now hazard documented: vendor designed hotplug interacts with vendor firmware tool causing kernel panics making the power saving pathway reliability sensitive — connectx evidence cautionary.
