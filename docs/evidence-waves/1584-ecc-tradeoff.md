# Wave: entry 1584 (2026-12-24)

## 1584. ecc trades crash rate for silent corruption: enabling it doubles some crash fit rates because benign double-bit errors become crashes — but silent data corruption falls tenfold — gpu error study — https://www.osti.gov/servlets/purl/1185857
- Grade: A (peer-reviewed HPC measurement)
- Bucket: reliability. ECC's cost-benefit is outcome-selective: SDC drops an order of magnitude while crash rates can RISE (benign double-bit errors convert into crashes). For inference serving that is the right trade — a wrong token is worse than a restart — but operators should expect MORE crashes after enabling ECC, not fewer, and interpret them as protection working. Unprotected logic/scheduler/queue structures remain the residual corruption source.
