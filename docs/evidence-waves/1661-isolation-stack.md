# Wave: entry 1661 (2026-12-24)

## 1661. full cpu isolation reduces os noise from 0.55 percent to 0.00001 percent: the complete stack measured — governor plus isolcpus plus nohz_full plus rcu offload plus irq removal — rtla measurement — https://doi.org/10.1109/tc.2022.3187351
- Grade: A (peer-reviewed measurement)
- Bucket: os-noise. The definitive isolation measurement: six-hour osnoise traces show the full best-practice stack reducing noise five orders of magnitude, with CPU isolation as the dominant factor. Partial measures give partial results — the stack is a package. Validates the project's noise-reduction direction while quantifying the ceiling: complete elimination requires the full boot-parameter-plus-runtime stack, and even then 200-900us events persist per earlier findings.
