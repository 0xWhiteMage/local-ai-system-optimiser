# Wave: entry 1493 (2026-12-24)

## 1493. security mitigation costs diverge between performance and energy: retbleed ibpb costs 0.4 percent runtime but saves 7.1 percent energy — systematic kernel measurement — https://fabianrauscher.com/papers/powerkernel.pdf
- Grade: A (systematic automated measurement)
- Bucket: measurement. Performance and energy costs can have opposite signs: the retbleed IBPB mitigation costs 0.4% runtime while SAVING 7.1% energy on apache — mechanisms that serialize execution can reduce power waste. Evaluating system configuration on performance alone misses the energy dimension entirely; the two axes genuinely decouple.
