# Wave: entry 5080 (2026-12-26)

## 5080. gb10 wifi drops become permanent outages because networkmanager retries once then marks the connection failed forever making a one-second ap blip a physical-touch outage — production incident — https://github.com/vysecurity/dgx-spark-wifi-reliability-fix

- Grade: C+ (documented production failure with logs)
- Bucket: gb10. The wifi fragility mechanism: single-retry networkmanager behavior makes transient drops permanent on headless nodes — operational evidence. wifi target relevance.
