# 802.11 DCF and Frame Duration Analysis

## Objective
Study how the Distributed Coordination Function (DCF) shares the wireless medium by examining frame types and the Duration/NAV mechanism in captures.

## Tools
- Wireshark
- 802.11 capture files from two different PHY variants

## What I configured / built
- Identified management, control and data frame types in the captures
- Located the Duration field that sets other stations' Network Allocation Vector (NAV) timers
- Compared Duration values across frame types and between the two captures

## Result
Explained, from real frames, how stations reserve the medium and defer transmission, and how that shows up in the Duration field.

## Skills for SOC / IT support
Frame-level understanding of 802.11 medium access; helps diagnose wireless contention, hidden-node style problems and abnormal management/control traffic in a SOC investigation.
