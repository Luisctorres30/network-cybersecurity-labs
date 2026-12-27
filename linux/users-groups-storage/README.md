# Users, Groups, Permissions and Added Storage

## Objective
Create users and groups with correct ownership, password aging and home directories, and add mounted storage for shared and admin data.

## Tools
- Linux user/group administration tools, /etc/fstab, mount/df

## What I configured / built
- Created users and an admins group, set home-directory permissions (private by default) and forced password change at first login
- Partitioned/formatted added disks and mounted them for common and admins-only data
- Made mounts persistent through /etc/fstab and verified with test files

## Result
Accounts, group-based access and persistent mounts all verified in the lab report.

## Skills for SOC / IT support
Identity and access management on Linux, least-privilege permissions, password policy, and storage administration.
