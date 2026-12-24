# Wave: entry 1643 (2026-12-24)

## 1643. 63 percent of os jitter comes from timer interrupts: fine-grained kernel instrumentation attributes the rest mostly to eliminable daemons — jitter identification study — https://doi.org/10.1109/clustr.2007.4629247
- Grade: A- (peer-reviewed measurement)
- Bucket: os-noise. The largest single jitter source is the kernel's own timer interrupt, but the remainder is mostly eliminable daemon activity. Noise reduction is therefore partially actionable (daemon elimination) and partially structural (timer design) — validating the project's service-reduction approach while bounding what it can achieve. Jitter attribution requires instrumentation, not guessing.
