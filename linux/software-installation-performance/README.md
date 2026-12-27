# Software Installation and Network Performance Testing

## Objective
Install software two ways — from packages and from source — and measure the network honestly.

## Tools
- DNF/RPM packages (Apache httpd), source build (Netperf), SCP

## What I configured / built
- Installed and verified Apache httpd from the package repositories
- Compiled Netperf from source and ran its server/client throughput tests
- Compared SCP transfer speed with raw Netperf throughput and explained the gap (SSH encryption CPU cost vs. raw network speed)

## Result
Working web server package, a from-source build, and a measured, explained performance comparison.

## Skills for SOC / IT support
Package management, building from source, and performance troubleshooting that separates encryption overhead from link capacity.
