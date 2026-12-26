# Wave: entry 5699 (2026-12-26)

## 5699. nvidia uvm breaks cuda after suspend resume requiring module removal and reinsertion before cuinit works again making suspend resume unreliable on nvidia inference machines and strengthening the case for headless always on or full shutdown rather than sleep — vendor forum documented multi system — https://forums.developer.nvidia.com/t/bug-nvidia-uvm-needs-to-be-removed-and-re-inserted-in-order-to-work-after-wakeup-from-suspend/188453/15

- Grade: B (vendor forum documented, replicated across systems)
- Bucket: reliability-evidence. The suspend hazard documented: cuda breaks across suspend making sleep states unreliable for nvidia inference machines — documented.
