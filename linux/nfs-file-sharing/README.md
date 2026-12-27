# NFS File Sharing with Export Controls

## Objective
Share directories over NFS with different trust levels per share, and prove the permissions behave as intended.

## Tools
- NFS server (nfs-server.service), /etc/exports, showmount/netstat verification

## What I configured / built
- Exported a temp share with no_root_squash, a development share with root_squash and group-owned setgid permissions, and a public share
- Connected from a second host and created test files as different users to verify ownership/squashing behaviour
- Confirmed the established NFS connection from the server side

## Result
Three shares with deliberately different security postures, each verified from a client.

## Skills for SOC / IT support
NFS administration, root-squash security implications, group permissions, and verifying access controls by testing as real users.
