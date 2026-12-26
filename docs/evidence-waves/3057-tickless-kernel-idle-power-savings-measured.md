# Wave: entry 3057 (2026-12-26)

## 3057. kernel timer ticks prevent idle power states: a non-tickless 1000hz kernel costs 2.75 percent more idle power and tick events increase up to 102x — measurement — https://people.ac.upc.edu/fcazorla/articles/vjimenez_pact_2010.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: energy. The idle-power architecture documented: every timer interrupt forces cores out of deep sleep — kernel configuration is an idle energy variable independent of workload. Modern tickless kernels exist precisely because polling idleness costs power. For inference servers the idle cost matters less than the always-on cost, but for battery and edge deployments the kernel config is a power decision.
