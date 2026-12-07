# Nmap - Network Mapper

## Purpose

Discover network hosts and inspect open ports
on authorised networks.

## Common Flags

-sn : Host discovery without port scan
-sT : TCP connect scan
-sS : TCP SYN scan
-sV : Service version detection
-p : Specify ports
-O : Operating system detection
-oN : Save normal text output
-oX : Save XML output
-v : Verbose output

## Examples

nmap -sn 192.168.56.0/24
nmap 192.168.56.101
nmap -p 22,80,443 192.168.56.101
nmap -sV 192.168.56.101
nmap -oX scan_results.xml 192.168.56.101

## Port States

Open : Application is accepting connections
Closed : Port is reachable but not listening
Filtered : Filtering prevents determination

## Practical Application

Used in my Linux Network Scanner Dashboard
to discover hosts and generate XML scan results.

The XML results can be processed and displayed
through a web dashboard.

## Important Notes

Only scan networks and systems you own
or have explicit permission to test.

Some scan types require elevated privileges.
