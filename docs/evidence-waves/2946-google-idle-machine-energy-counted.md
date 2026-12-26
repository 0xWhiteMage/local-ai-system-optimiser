# Wave: entry 2946 (2026-12-26)

## 2946. google-scale ai energy accounting includes idle machine energy as a first-class component: reserved capacity idle for availability must be factored into per-prompt footprints — production measurement boundary documentation — https://services.google.com/fh/files/misc/measuring_the_environmental_impact_of_delivering_ai_at_google_scale.pdf

- Grade: A (vendor production documentation)
- Bucket: power. The idle-capacity energy truth: production serving requires headroom for spikes and failover, and that headroom burns power doing nothing — per-token energy claims that count only active compute systematically understate real cost. Utilization is an energy-efficiency variable at the fleet level: a server at low utilization wastes its idle baseline across fewer tokens. Capacity planning and energy accounting are the same decision.
