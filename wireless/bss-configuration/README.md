# Basic Service Set (BSS) WLAN Configuration

## Objective
Build a small infrastructure WLAN in a basic service set topology, first on physical hardware and then again in simulation, and associate a wireless client with it.

## Tools
- Linksys wireless router and EnGenius USB wireless adapter (hands-on part)
- Cisco Packet Tracer (simulation part)

## What I configured / built
- Configured the access point: SSID, SSID broadcast, channel/band settings and WPA2-Personal (AES) security
- Changed the router's administrative password from its default
- Associated a workstation through the external wireless adapter and verified the client received network access through the AP
- Repeated the same design in Packet Tracer with simulated AP and clients, including WPA2-PSK association
- Reset the physical router to factory defaults at the end of the lab

## Result
Working BSS WLAN in both the physical lab and the simulator, with an authenticated, associated client passing traffic through the AP.

## Skills for SOC / IT support
AP configuration and hardening basics (default credentials, WPA2/AES), client association troubleshooting, and validating a design in simulation before touching production hardware.
