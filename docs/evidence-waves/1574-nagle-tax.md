# Wave: entry 1574 (2026-12-24)

## 1574. nagle interaction with small writes measurably inflates latency: 19 percent mean increase even with fully-buffered io — application-network analysis — https://doi.org/10.1145/346000.346012
- Grade: A (peer-reviewed measurement, classic)
- Bucket: networking. Nagle's tax documented: even correctly buffered applications pay 19% mean latency inflation from the Nagle-delayed-ACK interaction — and line-buffered writes fare far worse. TCP_NODELAY exists because the default costs real latency for request-response traffic. Small-write patterns in inference serving (status events, streaming chunks) hit exactly this pathology.
