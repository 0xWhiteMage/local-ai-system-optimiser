# Wave: entry 4620 (2026-12-26)

## 4620. package idle power drops from 49.5w in shallow pc0idle to 12.5w in deep pc6 but deep states cost over 50 microseconds wake latency making the idle power saving a latency tradeoff of 37w versus 50us — measurement — https://arxiv.org/abs/2204.10466

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-power. The cstate tradeoff exact: 37w of idle savings costs 50us wake latency making deep sleep correct for batch workloads and wrong for latency-sensitive serving — 37w versus 50us. Tradeoff quantified. linuxpower validated.
