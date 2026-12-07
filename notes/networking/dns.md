# DNS - Domain Name System

## Purpose

Resolve domain names and retrieve
other DNS records.

## Common Record Types

A : IPv4 address
AAAA : IPv6 address
CNAME : Alias
MX : Mail server
NS : Name server
TXT : Text record
PTR : Reverse DNS record

## Dig

dig example.com
dig example.com A
dig example.com MX
dig example.com +short
dig @8.8.8.8 example.com
dig -x 8.8.8.8

+short : Simplified output
+trace : Trace DNS delegation
-x : Reverse lookup

## Nslookup

nslookup example.com
nslookup example.com 8.8.8.8

## Related Commands

getent hosts example.com
resolvectl status
resolvectl query example.com

## Configuration Files

/etc/resolv.conf
/etc/hosts

## Important Notes

DNS commonly uses port 53 over UDP and TCP.

DNS problems can prevent hostname resolution
even when network connectivity is working.

resolvectl is used on systems running
systemd-resolved.
