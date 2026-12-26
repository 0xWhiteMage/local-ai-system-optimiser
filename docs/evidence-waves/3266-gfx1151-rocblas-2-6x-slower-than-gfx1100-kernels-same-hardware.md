# Wave: entry 3266 (2026-12-26)

## 3266. rocblas kernels compiled for gfx1151 run 2-6x slower than gfx1100 kernels on the same physical strix halo hardware: kernel-target mismatch masquerades as hardware limitation — measurement — https://github.com/ROCm/TheRock/issues/9130

- Grade: B (vendor-tracker measurement)
- Bucket: amd-platform. The kernel-compilation-target effect documented: library kernels target the wrong architecture revision and lose most of the hardware's compute — identical silicon performs 2-6x apart purely from build configuration. Explains the rocm-vulkan asymmetry persistence: the gap is artifact not physics. Hardware comparisons using vendor libraries measure the library not the hardware.
