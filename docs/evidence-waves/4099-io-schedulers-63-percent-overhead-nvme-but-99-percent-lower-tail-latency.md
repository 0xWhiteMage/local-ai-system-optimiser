# Wave: entry 4099 (2026-12-26)

## 4099. linux io schedulers introduce up to 63.4 percent throughput overhead on nvme but kyber and bfq deliver 99.3 percent lower p99 latency under interference: the tradeoff is throughput for tail — measurement — https://research.spec.org/icpe_proceedings/2024/proceedings/p154.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-io. The scheduler inversion quantified: io schedulers cost massive throughput on fast nvme yet provide near-perfect tail latency isolation making scheduler choice a throughput-versus-tail decision with no free lunch — io scheduling is a latency-throughput tradeoff. Fast disks make schedulers expensive. Tail isolation costs throughput.
