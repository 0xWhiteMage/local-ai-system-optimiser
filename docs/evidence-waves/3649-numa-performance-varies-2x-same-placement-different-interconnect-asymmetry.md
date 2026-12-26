# Wave: entry 3649 (2026-12-26)

## 3649. numa performance varies more than 2x under identical thread-data placement depending on interconnect topology: greatest total bandwidth beats fewest hops contradicting conventional hop-minimization wisdom — measurement — https://people.ece.ubc.ca/~sasha/papers/atc15-final165.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The interconnect-asymmetry insight documented: node-pair bandwidth varies so much that which remote node matters as much as whether remote — placement algorithms ignoring topology leave 2x on the table. Total bandwidth is the optimization target not hop count. Numa optimization is topology-specific by construction.
