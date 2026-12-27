# Enterprise WLAN with Ubiquiti UniFi (Lab E)

## Objective
Build an enterprise WLAN on a second vendor platform (Ubiquiti UniFi) and validate it from the management dashboard.

## Tools
- UniFi Dream Machine Pro (UDM Pro) as gateway/controller
- UniFi USW-16-PoE switch
- Two UniFi AC Pro access points

## What I configured / built
- Stood up the gateway, PoE switch and two APs as one managed site
- Created the team SSID and brought clients onto the network
- Read the UniFi dashboard health indicators: association, authentication, DHCP and DNS success rates, plus WAN warnings (upstream NAT detected)

## Result
Live multi-AP UniFi network with clients connecting successfully and 100% association/authentication/DHCP/DNS success shown on the dashboard during the lab.

## Skills for SOC / IT support
Multi-vendor WLAN administration, PoE switching, dashboard-driven troubleshooting (separating association, auth, DHCP and DNS failures), and NAT awareness at the WAN edge.
