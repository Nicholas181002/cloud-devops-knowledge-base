# LVM - Logical Volume Manager

## Purpose

Manage storage flexibly by combining physical
storage into volume groups and logical volumes.

## Architecture

Physical Volume (PV)
        |
Volume Group (VG)
        |
Logical Volume (LV)
        |
Filesystem
        |
Mount Point

## Common Commands

pvs : Display physical volumes
vgs : Display volume groups
lvs : Display logical volumes

pvcreate : Initialise physical volume
vgcreate : Create volume group
lvcreate : Create logical volume
vgextend : Add storage to volume group
lvextend : Extend logical volume
lvreduce : Reduce logical volume

## Common Flags

-L : Specify storage size
-l : Specify logical extents
-n : Specify logical volume name
-r : Resize supported filesystem with volume

## Example Workflow

sudo pvcreate /dev/sdb1
sudo vgcreate vg_data /dev/sdb1
sudo lvcreate -L 5G -n lv_data vg_data
sudo mkfs.ext4 /dev/vg_data/lv_data
sudo mkdir -p /mnt/data
sudo mount /dev/vg_data/lv_data /mnt/data

## Extend Logical Volume

sudo lvextend -r -L +2G /dev/vg_data/lv_data

## Important Notes

PV represents physical storage.
VG represents a storage pool.
LV represents allocated logical storage.

LVM allows flexible storage allocation.

Reducing volumes can cause data loss.
Not all filesystems support shrinking.

Practise using a dedicated virtual lab disk.
