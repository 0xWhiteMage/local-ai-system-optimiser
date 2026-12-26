# Wave: entry 4856 (2026-12-26)

## 4856. power-profiles-daemon always sets the powersave governor regardless of profile and outperforms tuned performance profile because of the intel_pstate inversion making distro tooling accidentally correct — documented — https://bugzilla.redhat.com/show_bug.cgi?id=2522083

- Grade: A- (documented investigation)
- Bucket: linux-power. The accidental correctness: ppd beats tuned precisely because it ignores governor semantics making distro power tooling correct for the wrong reason — accidental. inversion-driven. tooling cannot be trusted semantically.
