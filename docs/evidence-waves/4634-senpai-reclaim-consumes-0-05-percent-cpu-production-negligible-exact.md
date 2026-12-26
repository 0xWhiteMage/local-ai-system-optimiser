# Wave: entry 4634 (2026-12-26)

## 4634. senpai-driven memory reclaim consumes only 0.05 percent of all cpu cycles in production making proactive memory harvesting nearly free when psi-guided — production measurement — https://pdl.cmu.edu/PDL-FTP/NVM/tmo_asplos22.pdf

- Grade: A (production measurement, Meta, ASPLOS)
- Bucket: linux-memory. The senpai cost exact: psi-guided reclaim is essentially free at 0.05 percent cpu because it stops before the expensive scattered-object regime — gentle reclaim nearly free. Correct stopping. Production proven.
