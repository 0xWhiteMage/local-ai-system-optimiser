# Wave: entry 2077 (2026-12-25)

## 2077. gb10 unified memory telemetry is structurally absent: nvml memory clock returns n/a, cupti uvm events missing on hardware-coherent uma — psi is the only reliable stall signal — measurement tooling analysis — https://github.com/parallelArchitect/gb10-uma-diagnostics
- Grade: B+ (measurement tooling analysis)
- Bucket: gb10-platform. The measurement-blindness problem documented: standard gpu telemetry does not exist on hardware-coherent unified memory — operators cannot observe memory clocks or uvm events directly. Psi emerges as the only reliable memory-stall signal. Explains why gb10 tuning folklore spreads: the instrumentation that would settle arguments doesn't exist. The project's measurement-first philosophy is partly disarmed on this platform — controlled experiment is the only evidence path.
