# Wave: entry 3155 (2026-12-26)

## 3155. psi averages grow too slowly to catch memory spikes before systems become unusable: production mobile deployment requires trigger-based monitoring rather than polling averages — production documentation — https://lpc.events/event/2/contributions/221/attachments/45/52/02._PSI_monitor_for_memory_pressure_detection.pdf

- Grade: A (production vendor documentation)
- Bucket: linux-memory. The psi usage nuance documented by its own ecosystem: the 10/60/300-second averages are trend instruments, not alarms — event-triggered monitoring is the production-viable interface. Refines the psi detection shipped in the doctor: averages detect sustained thrashing but spike protection needs triggers. Memory-pressure response time is the binding constraint.
