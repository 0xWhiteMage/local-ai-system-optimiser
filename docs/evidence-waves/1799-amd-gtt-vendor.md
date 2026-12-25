# Wave: entry 1799 (2026-12-25)

## 1799. amd official rocm documentation now specifies gtt semantics on strix halo: gtt defines mappable system ram for user processes, dynamic not permanently reserved, default approximately 50 percent of ram — vendor documentation — https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html
- Grade: A+ (vendor documentation)
- Bucket: memory-management. VENDOR CONFIRMATION of the amdmem evidence base: AMD now documents that GTT sizing controls how much system memory user GPU processes can map, that it is dynamic and reclaimable, and that the 50% default is a tunable limit not a hardware property. The terminology chaos documented too — vram/carve-out/gart/dedicated are used interchangeably in firmware menus, so bios-setting advice misleads. This materially strengthens the amdmem promotion evidence: the mechanism is now vendor-documented, what remains is cross-system measurement of specific values.
