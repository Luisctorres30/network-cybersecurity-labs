# Rogue AP and Rogue Client Detection and Containment

## Objective
Use a Cisco wireless LAN controller to classify neighbouring access points and clients, and to respond to rogue devices.

## Tools
- Cisco 2504 wireless LAN controller and managed APs
- Smartphones as test clients

## What I configured / built
- Reviewed how the controller classifies APs (friendly, malicious, unclassified) and raises traps/alerts for unmanaged devices
- Joined test clients to the managed WLAN and observed them from the controller
- Studied containment options for rogue APs/clients versus alert-only monitoring, including the legal caution around containing devices you do not own
- Noted the effect of client MAC-address randomization on tracking devices

## Result
Hands-on view of rogue detection from the controller side, with a clear contain-vs-alert decision framework.

## Skills for SOC / IT support
Directly SOC-relevant: rogue AP detection, wireless IDS alerts/traps, asset classification, and knowing when containment is appropriate versus when to escalate.
