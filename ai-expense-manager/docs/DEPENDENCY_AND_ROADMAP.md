# Dependency, Future Scope and Roadmap

- **Google Play `READ_SMS` Policy:** Restricted permission—avoid `READ_SMS` entirely in V1 to prevent Play Store rejection; use opt-in `NotificationListenerService` (explicitly excluding OTPs and disclosing on-device parsing).
- **OEM Battery Killers:** Add an in-app Battery Optimization diagnostic guide (like reminder apps) so notification listeners don't silently stop on Xiaomi/Samsung/Vivo.
- **Pre-Build Validation:** Prototype the local notification + receipt parser on 30 real Indian UPI/bank messages & receipts first to verify `>90%` accuracy before building full UI.
