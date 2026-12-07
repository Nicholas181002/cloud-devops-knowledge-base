# Ping

## Purpose

Test network reachability and measure
round-trip latency using ICMP.

## Common Flags

-c : Specify packet count
-i : Specify interval
-W : Specify response timeout
-4 : Use IPv4
-6 : Use IPv6

## Examples

ping 192.168.56.101
ping -c 4 8.8.8.8
ping -c 4 google.com
ping -i 2 8.8.8.8
ping -c 4 -W 2 8.8.8.8

## Troubleshooting

ping -c 4 127.0.0.1
ping -c 4 GATEWAY_IP
ping -c 4 8.8.8.8
ping -c 4 google.com

## Important Notes

If an IP address responds but a hostname
does not resolve, investigate DNS.

Packet loss may indicate network problems.

Some systems block ICMP, so failed ping
does not always mean a host is offline.

Ctrl+C stops continuous ping.
