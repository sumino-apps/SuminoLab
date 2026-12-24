# Documented Product Baseline: Wi-Fi & Network Analyzer (Archived NO-GO Reference)

> **Status:** Recommended **NO-GO**. Documented only so scope limits are clear if ever revisited as a tiny open-source or hardware-companion tool.

## 1. Technically Feasible Scope on Modern Non-Root Android
1. **Throttled Wi-Fi Channel & RSSI Viewer:** 2.4 / 5 / 6 GHz spectrum and signal meter using `WifiManager.getScanResults()` (constrained to 4 scans/2 min unless Developer Options throttle override is toggled by the user).
2. **Local Subnet Ping / mDNS / SSDP / Port Probe:** Uses `InetAddress.isReachable`, mDNS (`NsdManager`), UPnP/SSDP, and TCP connect sweeps instead of `/proc/net/arp` (significantly slower and misses firewalled hosts that drop ICMP/TCP).
3. **Ping / Traceroute / DNS Lookup / Speed Check:** Standard socket latency & packet-loss tools.

## 2. Features No Longer Reliable Without Root or External Hardware
- Passive real-time unknown-MAC intruder detection (broken by MAC randomization + ARP restrictions).
- Continuous background Wi-Fi coverage heatmapping without throttling.
