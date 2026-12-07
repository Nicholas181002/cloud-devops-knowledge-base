# Storage Management

## lsblk

List physical and virtual block devices.

lsblk
lsblk -f
lsblk -a
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS

-f : Display filesystem information
-a : Include empty devices
-o : Specify output columns
-p : Display full device paths

## Common Output Columns

NAME : Device name
SIZE : Storage capacity
TYPE : Device type
RM : Removable device indicator
RO : Read-only indicator
FSTYPE : Filesystem type
MOUNTPOINTS : Mounted locations

RM 0 : Non-removable
RM 1 : Removable

## blkid

Display filesystem UUIDs and types.

sudo blkid
sudo blkid /dev/sdb1

## df - Disk Free

Display filesystem usage.

df -h
df -Th
df -i

-h : Human-readable sizes
-T : Display filesystem type
-i : Display inode usage

## du - Disk Usage

Display file and directory usage.

du -sh /var/log
du -ah /var/log
du -h --max-depth=1 /home

-s : Display summary
-h : Human-readable sizes
-a : Include individual files

## Important Notes

lsblk lists block devices, not all hardware.
df shows filesystem usage.
du shows file and directory usage.

Mouse and keyboard devices are not normally
listed by lsblk.

Use lsusb to inspect USB devices.
