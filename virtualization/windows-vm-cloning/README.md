# Windows VM Creation and Cloning

## Objective
Create Windows guest VMs and clone them into identical, independently identified systems.

## Tools
- Desktop hypervisor (VirtualBox/VMware-class), Windows 10 Education guests, PowerShell host reports

## What I configured / built
- Built a Windows guest VM and cloned it, then renamed the clones so each had its own hostname/identity
- Verified each clone's OS version, network adapter and IP configuration with a generated host information report
- Compared host (physical lab PC) and guest reports side by side

## Result
Two cloned Windows VMs running with distinct identities, documented by host reports.

## Skills for SOC / IT support
VM lifecycle basics, cloning for lab/test environments, and verifying guest identity/configuration after deployment.
