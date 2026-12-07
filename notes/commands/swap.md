# Swap

## Purpose

Provide disk-backed space for memory pages
when the operating system needs it.

Swap is slower than physical RAM.

## Common Commands

free -h : Display RAM and swap usage
swapon --show : Display active swap
mkswap : Initialise swap area
swapon : Enable swap
swapoff : Disable swap

## Common Flags

swapon -a : Enable configured swap areas
swapon -s : Display swap summary
swapoff -a : Disable all swap areas

## Create a Swap File

sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

## Persistent Swap

Example /etc/fstab entry:

/swapfile none swap sw 0 0

## Disable Swap

sudo swapoff /swapfile

## Important Notes

Swap does not replace physical RAM.
Swap can help manage memory pressure.

Heavy swap activity can reduce performance.

Some filesystems require different swap
file creation procedures.

Check available RAM before disabling swap.
