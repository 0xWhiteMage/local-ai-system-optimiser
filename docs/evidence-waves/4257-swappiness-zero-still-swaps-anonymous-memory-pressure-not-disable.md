# Wave: entry 4257 (2026-12-26)

## 4257. swappiness zero does not disable swapping because kernel still swaps anonymous memory under high pressure: swappiness is a preference not a switch making zero not a swap disable — measurement — https://kubernetes.io/blog/2025/08/19/tuning-linux-swap-for-kubernetes-a-deep-dive/

- Grade: A- (vendor documentation)
- Bucket: linux-memory. The swappiness misconception corrected: zero swappiness still allows swapping under pressure making swappiness tuning unable to prevent swap — swappiness is not a switch. Zero still swaps. Pressure overrides preference.
