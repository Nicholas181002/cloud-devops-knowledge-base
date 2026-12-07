# SS and Netstat

## Purpose

Inspect network sockets, connections
and listening ports.

## Common SS Flags

-t : TCP sockets
-u : UDP sockets
-l : Listening sockets
-n : Numeric addresses and ports
-p : Display associated processes
-a : All sockets
-s : Display summary

## Examples

ss -tuln
sudo ss -tulnp
ss -tan
ss -s
ss -ltn
ss -ltnp 'sport = :80'

## Netstat

netstat -tuln
sudo netstat -tulnp
netstat -rn

-r : Display routing table
-n : Numeric output

## Common Port Numbers

22 : SSH
53 : DNS
80 : HTTP
443 : HTTPS
3306 : MySQL
5432 : PostgreSQL

## Important Notes

SS is the modern alternative to Netstat.

A listening port does not guarantee that
the port is reachable through the firewall.

sudo may be needed to display process details.
