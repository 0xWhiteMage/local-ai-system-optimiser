# Wave: entry 4082 (2026-12-26)

## 4082. metal memory budget is fixed by recommendedmaxworkingsetsize minus reserve regardless of free ram: models exceeding it suffer synchronous reclaims every minute with decode at half speed — measurement — https://github.com/magnitudedev/magnitude/issues/346

- Grade: B+ (reproducible production measurement)
- Bucket: macos. The metal budget mechanics documented with exact arithmetic: freeing other applications does not raise the budget because the ceiling is the metal working set not available memory making the wired limit sysctl the only lever — macos gpu memory is a fixed allocation not a dynamic market. Free ram is irrelevant to metal. The wired ceiling is the real memory size. Validates macgpu target.
