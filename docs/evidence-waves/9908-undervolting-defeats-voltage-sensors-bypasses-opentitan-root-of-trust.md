# Wave: entry 9908 (2026-12-26)

## 9908. Chypnosis undervolting-attack demonstration across multiple FPGAs: undervolting can indirectly stop a target circuit clock while retaining stored data, enabling static side-channel extraction — and crucially it blocks the state-clearing stage of defenses designed against stopped-clock attacks. Rapidly dropping supply voltage disables the response mechanism of voltage sensors designed specifically to detect fault injection, demonstrated bypassing both soft and hard sensor IPs AND the alert handler of the OpenTitan root of trust responsible for hardware threat responses. Voltage manipulation is not merely a reliability hazard but a security-instrument defeat: the sensors meant to catch the attack are themselves disabled by the attack, and the failure is silent — the alert layer reports nothing while secrets become extractable. Systems exposing undervolting controls accept a security-surface expansion that bypasses the detectors designed to bound it. Strong evidence for keeping undervolting prohibited rather than experimental. https://arxiv.org/abs/2504.11633

- Grade: A
- Bucket: security-privacy
