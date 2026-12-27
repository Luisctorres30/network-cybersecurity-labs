# Centralized Logging and Log Analysis

## Objective
Route log messages to the right files and find specific events across local and remote logs.

## Tools
- rsyslog facilities/priorities, /var/log (maillog, cron, secure, messages), remote logging from a peer host

## What I configured / built
- Configured rules so test messages landed in the intended log files by facility/severity
- Received authpriv messages from a second host into the secure log
- Located Apache autoindex errors in the messages log and interpreted them

## Result
Test events traceable to exactly the right files, including remotely received authentication logs.

## Skills for SOC / IT support
Log routing and analysis — the daily bread of SOC work: knowing which log holds which evidence and reading it under pressure.
