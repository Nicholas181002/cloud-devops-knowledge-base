# IP Command

## Purpose

Inspect and manage network interfaces,
IP addresses and routing tables.

## Common Commands

ip addr : Display IP addresses
ip link : Display network interfaces
ip route : Display routing table
ip neigh : Display neighbour table

## Common Flags

-br : Brief output
-4 : Display IPv4 information
-6 : Display IPv6 information
-s : Display statistics

## Examples

ip addr show
ip -br addr
ip -4 addr
ip link show
ip route show
ip route get 8.8.8.8
ip neigh show
ip -s link

## Interface Management

sudo ip link set enp0s8 up
sudo ip link set enp0s8 down

## Important Concepts

IP address : Network address of an interface
Subnet : Logical network address range
Gateway : Route to another network
MAC address : Link-layer hardware address

127.0.0.1 : IPv4 loopback address
/24 : 24-bit network prefix

## Important Notes

Changes made directly using ip commands
are usually temporary.

Disabling an interface may disconnect SSH.

ip is the modern replacement for many
ifconfig and route operations.
