# 802.11 Beacon Frame Analysis with Wireshark

## Objective
Use a protocol analyzer to understand what information IEEE 802.11 beacon frames carry about a basic service set.

## Tools
- Wireshark
- Pre-recorded 802.11 capture files (.pcap)

## What I configured / built
- Built display filters to isolate beacons from one specific access point out of a busy capture
- Adjusted the time display to study beacon interval behaviour
- Read beacon fields (SSID, BSSID, capabilities, supported rates, channel information) to reconstruct the BSS configuration from traffic alone

## Result
Extracted a specific network's configuration purely from its beacon frames and filtered a large capture down to a single AP's management traffic.

## Skills for SOC / IT support
Wireless packet analysis, Wireshark display-filter fluency, and recognizing AP identity/configuration from management frames — useful for rogue-AP and evil-twin investigations.
