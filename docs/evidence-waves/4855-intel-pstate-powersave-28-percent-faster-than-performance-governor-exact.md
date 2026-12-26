# Wave: entry 4855 (2026-12-26)

## 4855. on intel_pstate the powersave governor with epp performance compiles the kernel 28 percent faster than the performance governor because the performance governor disables the hwp autonomous selection making governor labels inverted in effect — documented investigation — https://bugzilla.redhat.com/show_bug.cgi?id=2522083

- Grade: A- (documented kernel bug investigation, TuneD maintainer request)
- Bucket: linux-power. The governor inversion documented: the performance governor is measurably slower than powersave-plus-epp because static max-frequency disables hardware-guided boosting making governor selection counterproductive — labels inverted. 28% backwards. cpugov experimental final.
