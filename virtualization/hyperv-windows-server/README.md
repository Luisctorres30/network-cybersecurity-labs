# Hyper-V with Windows Server 2022 Guest

## Objective
Run a server operating system as a Hyper-V guest on an internal virtual switch.

## Tools
- Microsoft Hyper-V, Windows Server 2022 Datacenter guest, internal virtual switch

## What I configured / built
- Created the Hyper-V host VM and a Windows Server 2022 guest on top of it
- Attached the server to an internal virtual switch (vEthernet) so it could talk to the host without direct external exposure
- Verified OS, adapter and addressing through host reports for both layers

## Result
Nested setup running: Windows Server 2022 guest on Hyper-V with internal-switch networking.

## Skills for SOC / IT support
Hyper-V fundamentals, server guest deployment, and virtual switch choices (internal vs. external) as a security decision.
