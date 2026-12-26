# Wave: entry 3835 (2026-12-26)

## 3835. production power-aware serving achieves 1.2-2.6x power savings through dynamic gpu frequency scaling without slo violations: frequency management works but requires closed-loop co-design — measurement — https://www.usenix.org/system/files/atc24-qiu.pdf

- Grade: A (production-validated usenix)
- Bucket: power-thermal. Critical nuance for the promotion question: frequency scaling saves power in production but the wins come from dynamic feedback-driven adjustment coordinated with batching and placement — not from static caps. A one-shot utility cannot replicate the mechanism. The promotion candidate bifurcates: static clock ceilings are bounded-tradeoff valid for decode-heavy single-user boxes, dynamic scaling needs daemon infrastructure. Different mechanisms, different evidence requirements.
