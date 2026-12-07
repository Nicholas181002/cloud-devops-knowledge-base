# Disk Partitioning

## Purpose

Divide a storage device into logical sections.

Partitions can contain separate filesystems,
swap space or LVM physical volumes.

## fdisk

sudo fdisk -l

-l : List partition tables

Open partition editor:

sudo fdisk /dev/sdb

Interactive Commands:

m : Display help
p : Print partition table
n : Create partition
d : Delete partition
w : Write changes and exit
q : Quit without saving

## parted

sudo parted -l
sudo parted /dev/sdb

## Filesystem Creation

sudo mkfs.ext4 /dev/sdb1
sudo mkfs.xfs /dev/sdb1

## Filesystem Checking

sudo fsck /dev/sdb1

-n : Do not perform repairs where supported
-y : Automatically approve repairs where supported

## Important Concepts

/dev/sdb : Entire disk
/dev/sdb1 : First partition

GPT : Modern partition table format
MBR : Traditional partition table format

## Important Notes

Partitioning and formatting are different.

Partitioning divides storage.
Formatting creates a filesystem.
Mounting makes the filesystem accessible.

Formatting destroys existing filesystem data.

Never practise destructive storage commands
on your main operating system disk.

Unmount filesystems before performing repairs.
