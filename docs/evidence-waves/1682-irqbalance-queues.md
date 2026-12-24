# Wave: entry 1682 (2026-12-24)

## 1682. irqbalance is volatile and large queues buy nothing: forwarding queue sizes add up to 30ms latency without throughput benefit, hyperthreading adds 1 mpps — bayesian factor analysis — https://doi.org/10.1145/3230718.3230726
- Grade: A (peer-reviewed measurement)
- Bucket: networking. Network tuning folklore measured properly: irqbalance produces volatile outcomes, large NIC queues cost latency (30ms!) without buying forwarding throughput, and low rx-usecs can induce receive livelock. The queue-size latency trade quantifies why network buffer tuning is a latency-throughput operating point — and why larger-is-better intuition is measurably wrong.
