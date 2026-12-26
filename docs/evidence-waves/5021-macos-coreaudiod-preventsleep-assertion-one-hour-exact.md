# Wave: entry 5021 (2026-12-26)

## 5021. coreaudiod holds preventuseridlesystemsleep assertions for hour-plus spans behind mediaanalysisd making background media analysis the hidden cause of headless sleep disorder — production incident — https://apple.stackexchange.com/questions/486444/headless-mac-mini-disconnects-ssh-remote-sessions-after-macos-26-4-update-da

- Grade: C+ (detailed production incident)
- Bucket: apple. The sleep assertion chain: mediaanalysisd holds audio assertions keeping the system in dark wake long enough to hit thermal limits — mechanism exact. validated.
